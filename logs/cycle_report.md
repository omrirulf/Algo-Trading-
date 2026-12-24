# Daily report

**24 Dec 2026, 16:43 Israel time (14:43 UTC)** · 80 names checked · 0 traded · 73 with a problem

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
| Argentina (ARGT) · Sector or country | **Stop raised.** At +0.53R, following the price. Stop-loss raised 70.65 → 70.80. |
| India (INDA) · Sector or country | **Stop raised.** At +0.72R, following the price. Stop-loss raised 53.19 → 52.91. |
| US media and communication (XLC) · Sector or country | **Stop raised.** At +2.73R, following the price. Stop-loss raised 111.95 → 113.48. |
| ASML (ASML) · Company | **Holding.** +0.37R, holding 2 shares. Stop-loss 1288.35. |
| Elbit Systems (ESLT) · Company | **Holding.** +2.33R, holding 5 shares. Stop-loss 814.88. |
| HDFC Bank (HDB) · Company | **Holding.** +4.35R, holding 51 shares. Stop-loss 27.66. |
| Royal Bank of Canada (RY) · Company | **Holding.** +0.73R, holding 1 shares. Stop-loss 184.05. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [The price at which ASML stock looks like a buy to me after its drop of about a third](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efe60f34661b7e7de70d1212f21&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fthe-price-at-which-asml-stock-looks-like-a-buy-to-me-after-its-drop-of-about-a-third%2far-AA2kgEaA&c=13047976989821380940&mkt=en-us)  
  <sub>The Motley Fool on MSN, 13h ago</sub>  
  The chipmaking equipment company's plans to boost production say a lot about its ability to weather tougher export restrictions.
- [ASML stock alert: Why the Match Act could be bad news for ASML and its peers](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efe60f34661b7e7de70d1212f21&url=https%3a%2f%2fwww.msn.com%2fen-us%2ftechnology%2ftech-companies%2fasml-stock-alert-why-the-match-act-could-be-bad-news-for-asml-and-its-peers%2far-AA2ke0xk&c=6191622167066784008&mkt=en-us)  
  <sub>Barchart on MSN, 30h ago</sub>  
  Every powerful chip powering today’s artificial intelligence (AI) revolution relies on a sophisticated manufacturing process, and ASML (ASML), the Dutch titan behind advanced chipmaking machines, sits ...
- [ASML Holding (ASML) Sees Demand Outpacing Supply. Can Upgrades Help?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efe60f34661b7e7de70d1212f21&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fasml-holding-asml-sees-demand-233201532.html&c=3701041855357226534&mkt=en-us)  
  <sub>Yahoo Finance, 23h ago</sub>  
  ASML Holding N.V. (NASDAQ:ASML) ranks eighth among the 10 stocks more popular with hedge funds than a $1.49 trillion electric carmaker. At the end of September 2026, hedge funds held $21.9 billion in ...
- [ASML Is Racing to Use the 150-Day Window to Protect Its China Servicing](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efe60f34661b7e7de70d1212f21&url=https%3a%2f%2fwww.briefs.co%2fnews%2fasml-is-racing-to-use-the-150-day-window-to-protect-its-chin%2f&c=9387482525857846413&mkt=en-us)  
  <sub>briefs, 21h ago</sub>  
  ASML will lobby during the MATCH Act's 150-day review to secure case-by-case licenses and continue servicing high-value machines in China to protect revenue.
- [My Playbook For The Export Controls Modernization Act](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efe60f34661b7e7de70d1212f21&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980044-my-playbook-for-export-controls-modernization-act&c=8724900889376289222&mkt=en-us)  
  <sub>Seeking Alpha, 25h ago</sub>  
  The Export Controls Modernization Act could curb Lam Research and ASML equipment sales and servicing in China, with less immediate risk to Nvidia.
- [Gabelli's John Belton: ASML not priced for perfection](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efe60f34661b7e7de70d1212f21&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fgabellis-john-belton-asml-not-priced-for-perfection%2fvi-AA2ke1vI&c=10963763376280493092&mkt=en-us)  
  <sub>CNBC on MSN, 25h ago</sub>  
  John Belton, Gabelli Funds portfolio manager, joins 'Closing Bell Overtime' to talk the day's market action, the impact of chip export controls, and more.
- [Congress Approves Tighter Chip Export Controls; Markets and Allies Push Back](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efe60f34661b7e7de70d1212f21&url=https%3a%2f%2fwww.briefs.co%2fnews%2fcongress-approves-tighter-chip-export-controls-markets-and-a%2f&c=3201753972583748520&mkt=en-us)  
  <sub>briefs, 28h ago</sub>  
  Congress approves tighter chip export controls to curb China's AI progress; markets fall as the EU and ASML push back and Beijing eyes rare-earth retaliation.
- [ASML遭美升級晶片管制波及！傳將遊說國會鬆綁 憂中國加速仿製曝光機](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efe60f34661b7e7de70d1212f21&url=https%3a%2f%2ftw.stock.yahoo.com%2fnews%2fasml%25E9%2581%25AD%25E7%25BE%258E%25E5%258D%2587%25E7%25B4%259A%25E6%2599%25B6%25E7%2589%2587%25E7%25AE%25A1%25E5%2588%25B6%25E6%25B3%25A2%25E5%258F%258A-%25E5%2582%25B3%25E5%25B0%2587%25E9%2581%258A%25E8%25AA%25AA%25E5%259C%258B%25E6%259C%2583%25E9%25AC%2586%25E7%25B6%2581-%25E6%2586%2582%25E4%25B8%25AD%25E5%259C%258B%25E5%258A%25A0%25E9%2580%259F%25E4%25BB%25BF%25E8%25A3%25BD%25E6%259B%259D%25E5%2585%2589%25E6%25A9%259F-233721726.html&c=10950512863685073827&mkt=en-us)  
  <sub>tw.stock, 23h ago</sub>  
  艾司摩爾擬遊說美國國會，盼放寬對中國曝光機銷售與維修限制，並保留逐案申請出口許可。 若《MATCH 法案》生效，艾司摩爾恐無法維修中國約345台浸潤式DUV曝光機，維修收入風險更大。 艾司摩爾警告禁維修恐損害智慧財產權，並加速中國替代技術；其美股週二跌3%。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,361.40 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 1,334.93 (+2.0%), 50d 1,438.99 (-5.4%), 200d 1,591.51 (-14.5%); 50d below 200d
Momentum: RSI(14) 48.7 | MACD -15.965 vs signal -31.687 (histogram 15.722)
Returns: 1d -0.3% | 5d -2.5% | 1m +1.9% | 3m -21.9%
52-week range: 1,065.52 - 1,989.44 (now 32.0% of the way up)
Volatility: ATR(14) 55.26 (4.1% of price) | annualised 20d 48.1%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 524.71B
Valuation: trailing P/E 33.60 | forward P/E 21.27 | P/B 1,168.96 | PEG n/a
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
Price target: mean 1,971.03 (+44.8% vs last close), range 828.66 - 2,815.52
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

- [Caterpillar vs. Vertiv: Which Industrial Stock Is a Better Buy for 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f07239b430abb9cbe6d01ec9820&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fcaterpillar-vs-vertiv-industrial-stock-215002809.html&c=10215192019076864798&mkt=en-us)  
  <sub>Yahoo Finance, 25h ago</sub>  
  Caterpillar's revenue reached almost $78 billion over the 12 months ended Sept. 30, while Vertiv's was more than $13 billion.
- [Is Too Much Of Your Money In Caterpillar Stock?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f07239b430abb9cbe6d01ec9820&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2ftoo-much-money-caterpillar-stock-201004963.html&c=6411928649485073352&mkt=en-us)  
  <sub>Yahoo Finance, 27h ago</sub>  
  Most people don't plan to have too much in one stock. You bought some Caterpillar shares years ago, or got them at work, and they grew into a big part of your savings. Then the stock fell about 46% ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 589.60 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 566.64 (+4.1%), 50d 601.63 (-2.0%), 200d 783.56 (-24.8%); 50d below 200d
Momentum: RSI(14) 54.0 | MACD -6.121 vs signal -14.519 (histogram 8.398)
Returns: 1d +0.5% | 5d +3.5% | 1m +9.1% | 3m -28.2%
52-week range: 510.45 - 1,064.90 (now 14.3% of the way up)
Volatility: ATR(14) 20.46 (3.5% of price) | annualised 20d 44.1%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 269.80B
Valuation: trailing P/E 23.14 | forward P/E 18.32 | P/B 12.56 | PEG n/a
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
Price target: mean 774.76 (+31.4% vs last close), range 575.00 - 1,013.00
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

- [Elbit Systems stock puts Kinetics up for sale at $300 million](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f08671c487fac6673fbfda55d34&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2felbit-systems-stock-puts-kinetics-up-for-sale-at-300-million%2f70698930&c=2327396248654525865&mkt=en-us)  
  <sub>Ad Hoc News, 13h ago</sub>  
  Elbit began building its Kinetics position in 1998 and completed the acquisition in 2009. The company paid $110 million for the remaining shares at that time. Calcalist reported that Elbit generated ...
- [埃尔比特系统收跌0.35%，成交额8255.69万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f08671c487fac6673fbfda55d34&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeksv7218883.shtml&c=12424849446865019871&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月24日，埃尔比特系统（ESLT）收跌0.35%，报844.39美元，成交额8255.69万美元，市值395.58亿美元。 公司最新财报显示，季度营收22.52亿美元，同比增长17.2%；净利润1.78亿美元，同比增长33.39%。 公司简介 该公司开发并提供一系列用于国防、国土安全和商业航空应用的空中、陆地和海军系统及产品。该公司的系统和产品安装在新平台上，同时也执行平台现代化项目。此外，该 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 840.70 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 778.39 (+8.0%), 50d 746.17 (+12.7%), 200d 784.38 (+7.2%); 50d below 200d
Momentum: RSI(14) 68.6 | MACD 36.349 vs signal 29.059 (histogram 7.290)
Returns: 1d -0.4% | 5d -0.2% | 1m +27.2% | 3m +14.4%
52-week range: 571.09 - 1,014.33 (now 60.8% of the way up)
Volatility: ATR(14) 23.24 (2.8% of price) | annualised 20d 24.0%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 39.42B
Valuation: trailing P/E 57.70 | forward P/E 41.27 | P/B 8.62 | PEG n/a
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
Price target: mean 854.83 (+1.7% vs last close), range 739.00 - 945.00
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

- [How to play Google stock at new 52-week lows](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2eff936142989a7f1da3c69ddda3&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fhow-to-play-google-stock-at-new-52-week-lows%2far-AA2kdi2y&c=15543867598147854582&mkt=en-us)  
  <sub>Barchart on MSN, 29h ago</sub>  
  Alphabet (GOOG) (GOOGL) is giving investors a rare opportunity to reconsider one of the market’s largest technology companies after shares recently sank to a new 52-week low, touching $259 on Dec. 16, ...
- [1 number tells me Alphabet's stock has never been this cheap before but there's a catch](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2eff936142989a7f1da3c69ddda3&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftechnology%2f1-number-tells-me-alphabet-s-stock-has-never-been-this-cheap-before-but-there-s-a-catch%2far-AA2kfvjG&c=10418694024981710195&mkt=en-us)  
  <sub>The Motley Fool on MSN, 15h ago</sub>  
  Selecting the right valuation metric is key.
- [AI Ate the Buybacks: Alphabet and Meta Went From $66 Billion to Zero](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2eff936142989a7f1da3c69ddda3&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f24%2fai-ate-the-buybacks-alphabet-and-meta-went-from-66-billion-to-zero%2f&c=5923845231532579154&mkt=en-us)  
  <sub>24/7 Wall St., 8h ago</sub>  
  Two of the biggest buyback machines in tech have quietly stopped repurchasing shares, and now both are selling stock instead. One of them looks better positioned to absorb the shift, and its next ...
- [Alphabet Stock Is Back Near GF Value After a 10.5% Four-Day Rally](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2eff936142989a7f1da3c69ddda3&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2falphabet-stock-back-near-gf-175802089.html&c=3253786846840135589&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  Alphabet shares edged 0.15% lower to $289.48 on Wednesday morning, holding most of a four-session run that followed its lower-cost Gemini model.
- [Senator Blumenthal Warns Meta, Google, OpenAI, SpaceX Chiefs Against Silencing Whistleblowers](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2eff936142989a7f1da3c69ddda3&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fsenator-blumenthal-warns-meta-google-open-ai-and-space-x-chiefs-against-silencing-whistleblowers%2fcNd1bHhRa72&c=1481177283513409849&mkt=en-us)  
  <sub>Stocktwits, 24h ago</sub>  
  Sen. Richard Blumenthal warned the chief executives of Meta Platforms (META), Alphabet's Google (GOOG, GOOGL), OpenAI and SpaceX (SPCX) Super Intelligence on Wednesday not to retaliate against whistle ...
- [Will Alphabet stock break $301.42 resistance amid buyer support?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2eff936142989a7f1da3c69ddda3&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4842638-alphabet-trades-flat-today-at%2f&c=5937320745194733637&mkt=en-us)  
  <sub>tradersunion, 32h ago</sub>  
  Alphabet stock holds steady today at $289.89, trading above short-term averages but below the longer-term trend.
- [Microsoft and Alphabet Have 6 Trading Days to Avoid Their First Losing Year Since 2022](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2eff936142989a7f1da3c69ddda3&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fmicrosoft-alphabet-6-trading-days-150813423.html&c=3963168899485446421&mkt=en-us)  
  <sub>Yahoo Finance, 32h ago</sub>  
  Two tech giants are posting blockbuster cloud growth, yet both are stuck in the red with the calendar running out. One is funding its AI buildout from cash, and the other is borrowing to keep pace.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 292.38 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 282.70 (+3.4%), 50d 292.61 (-0.1%), 200d 333.90 (-12.4%); 50d below 200d
Momentum: RSI(14) 55.6 | MACD -1.347 vs signal -4.333 (histogram 2.986)
Returns: 1d +1.0% | 5d +4.5% | 1m +4.8% | 3m -15.0%
52-week range: 262.57 - 402.62 (now 21.3% of the way up)
Volatility: ATR(14) 8.93 (3.1% of price) | annualised 20d 40.9%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.59T
Valuation: trailing P/E 15.28 | forward P/E 18.90 | P/B 5.45 | PEG n/a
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
Price target: mean 391.76 (+34.0% vs last close), range 300.00 - 500.00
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

- [Bank holiday tomorrow, 25 December: SBI, HDFC Bank, ICICI branches shut across India; check when banks will reopen](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0212a048d1a1ef4fe3eb14b18e&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fbank-holiday-tomorrow-25-december-sbi-hdfc-bank-icici-branches-shut-across-india-check-when-banks-will-reopen%2far-AA2kh267&c=1471020895086232280&mkt=en-us)  
  <sub>Mint on MSN, 10h ago</sub>  
  Banks across India, including SBI, HDFC Bank and ICICI Bank, will remain closed on 25 December for Christmas. The holiday will be followed by the fourth Saturday and Sunday, with branches scheduled to ...
- [HDFC Bank issues 2.42 lakh shares to employees; capital rises by just 0.0016%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0212a048d1a1ef4fe3eb14b18e&url=https%3a%2f%2fwww.psuconnect.in%2fbank-news%2fhdfc-bank-allots-2-42-lakh-shares-under-esop-rsu-plans%2f69940&c=16692487541175922277&mkt=en-us)  
  <sub>PSU Connect, 20h ago</sub>  
  HDFC Bank has issued 2,42,242 shares to employees. See the new share count and how little it changes existing holdings.
- [Anuh Pharma signs Rs. 25 crore term loan agreement with HDFC Bank](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0212a048d1a1ef4fe3eb14b18e&url=https%3a%2f%2fwww.indianpharmapost.com%2fnews%2fanuh-pharma-signs-rs-25-crore-term-loan-agreement-with-hdfc-bank-22753&c=4245125733283365054&mkt=en-us)  
  <sub>Indian Pharma Post, 23h ago</sub>  
  Anuh Pharma Limited has executed a term loan agreement with HDFC Bank Limited for Rs. 25 crore, as per the company’s disclosure to the stock exchanges.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.93 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 28.43 (-1.8%), 50d 26.05 (+7.2%), 200d 24.85 (+12.4%); 50d above 200d
Momentum: RSI(14) 53.0 | MACD 0.555 vs signal 0.776 (histogram -0.222)
Returns: 1d -1.0% | 5d -2.7% | 1m +1.4% | 3m +21.4%
52-week range: 21.36 - 36.54 (now 43.3% of the way up)
Volatility: ATR(14) 0.55 (2.0% of price) | annualised 20d 21.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 143.74B
Valuation: trailing P/E 18.02 | forward P/E 19.30 | P/B 11.12 | PEG n/a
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
Price target: mean 31.80 (+13.8% vs last close), range 26.20 - 36.00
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

- [JPMorgan’s Strategy Stake Rises 70% to 848,932 Shares in 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f00b1264ce890899aede4e9b1e1&url=https%3a%2f%2fcoincentral.com%2fjpmorgans-strategy-stake-rises-70-to-848932-shares-in-2026%2f&c=16473238773153201480&mkt=en-us)  
  <sub>CoinCentral, 10h ago</sub>  
  JPMorgan increased its Strategy holdings to 848,932 MSTR shares as the Bitcoin treasury company expanded its reserves to 855,000 BTC.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 311.07 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 309.67 (+0.5%), 50d 324.46 (-4.1%), 200d 326.09 (-4.6%); 50d below 200d
Momentum: RSI(14) 48.2 | MACD -5.601 vs signal -7.216 (histogram 1.615)
Returns: 1d +0.7% | 5d +3.4% | 1m -1.9% | 3m -9.3%
52-week range: 282.84 - 365.18 (now 34.3% of the way up)
Volatility: ATR(14) 6.25 (2.0% of price) | annualised 20d 23.1%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 826.08B
Valuation: trailing P/E 13.05 | forward P/E 12.15 | P/B 2.35 | PEG n/a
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
Price target: mean 369.96 (+18.9% vs last close), range 312.00 - 425.00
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

- [Exclusive: Louis Navellier sees S&P 500 surging 30% to 9,500 by end of 2027, favors Eli Lilly, tech and energy — 'There is no recession risk'](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0322d047998a28ebd8497530bc&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fexclusive-louis-navellier-sees-s-p-500-surging-30-to-9500-by-end-of-2027-favors-eli-lilly-tech-and-energy-there-is-no-recession-risk%2far-AA2kh2FF&c=7600155603446149084&mkt=en-us)  
  <sub>Benzinga on MSN, 10h ago</sub>  
  Investor Louis Navellier expects the S&P 500 to climb 30% to 9,500 by the end of 2027, favoring Eli Lilly and Co. (NYSE:LLY), technology and energy. Meanwhile, LPL Financial recommends underweighting ...
- [What Could Still Lift Eli Lilly Stock?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0322d047998a28ebd8497530bc&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fcould-still-lift-eli-lilly-124017853.html&c=10639873552656484301&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  The biggest thing that could still lift Eli Lilly stock is how many people have yet to start its weight-loss and diabetes drugs. Lilly already leads that market in the US, and its shares closed on ...
- [What Eli Lilly's Worst Falls Did to $500,000](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0322d047998a28ebd8497530bc&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2feli-lillys-worst-falls-did-175012081.html&c=13526525013026988006&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  Eli Lilly has been a great stock: $100,000 put in it a year ago is worth about $124,000 today. But it has also fallen hard. Its worst fall took more than two-thirds of its value, and the stock needed ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,341.29 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 1,369.15 (-2.0%), 50d 1,362.18 (-1.5%), 200d 1,158.01 (+15.8%); 50d above 200d
Momentum: RSI(14) 45.9 | MACD -11.903 vs signal -4.291 (histogram -7.612)
Returns: 1d +0.9% | 5d +1.2% | 1m -4.7% | 3m +13.3%
52-week range: 851.21 - 1,443.50 (now 82.7% of the way up)
Volatility: ATR(14) 31.92 (2.4% of price) | annualised 20d 19.6%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.19T
Valuation: trailing P/E 43.54 | forward P/E 26.36 | P/B 29.69 | PEG n/a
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
Price target: mean 1,531.43 (+14.2% vs last close), range 960.00 - 1,795.00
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

- [WMT vs. MELI: Which Retail Stock Offers Better Growth Prospects?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0a50314f24b9c1cac978add653&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fWMT%2fpressreleases%2f9413409%2fwmt-vs-meli-which-retail-stock-offers-better-growth-prospects%2f&c=2442086481121920786&mkt=en-us)  
  <sub>The Globe and Mail, 30h ago</sub>  
  In the third quarter of fiscal 2027, Walmart U.S. comparable sales, excluding fuel, increased 2.9%, supported by transaction growth and digital contributions. Continued investments in assortment, ...
- [Loan Book Risks Might Change The Case For Investing In MercadoLibre Stock (MELI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0a50314f24b9c1cac978add653&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2floan-book-risks-might-change-171151667.html&c=5463999140952139636&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  MercadoLibre is working through mixed realities, with Mercado Pago reaching 92.9 million monthly users and marketplace logistics and loyalty perks expanding, while investors scrutinize rising credit ...
- [The Ultimate Growth Stock to Buy and Hold Through 2030](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0a50314f24b9c1cac978add653&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f23%2fultimate-growth-stock-to-buy-and-hold-through-2030-meli%2f&c=8577531750301894185&mkt=en-us)  
  <sub>The Motley Fool, 30h ago</sub>  
  There's no single correct answer here, but I do like MercadoLibre (MELI +0.43%) as arguably the ultimate consumer-facing growth stock to own from now through 2030. If you aren't f ...
- [MercadoLibre收涨0.56%，成交额3.8亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0a50314f24b9c1cac978add653&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeksh1356659.shtml&c=17057729136594296707&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月24日，MercadoLibre（MELI）收涨0.56%，报1517.36美元，成交额3.8亿美元，市值769.26亿美元。 公司最新财报显示，季度营收107.5亿美元，同比增长45.09%；净利润4.48亿美元，同比增长6.41%。 公司简介 该公司的电子商务产品通过互联网平台实现零售和批发，旨在为用户提供一系列服务以促进商业交易。该公司的地理覆盖范围包括拉丁美洲的约18个国家。该公司的 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,537.00 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 1,480.09 (+3.8%), 50d 1,556.10 (-1.2%), 200d 1,720.23 (-10.7%); 50d below 200d
Momentum: RSI(14) 56.3 | MACD -10.944 vs signal -28.035 (histogram 17.091)
Returns: 1d +1.3% | 5d +6.3% | 1m +6.0% | 3m -12.3%
52-week range: 1,355.00 - 2,295.00 (now 19.4% of the way up)
Volatility: ATR(14) 47.84 (3.1% of price) | annualised 20d 30.3%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 77.93B
Valuation: trailing P/E 40.89 | forward P/E 29.02 | P/B 9.50 | PEG n/a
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
Price target: mean 2,129.68 (+38.6% vs last close), range 1,600.00 - 2,700.00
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

- [Unusual Put Option Activity in Microsoft Ahead of Earnings Next Month - Is MSFT Too Cheap Here?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efceaa648b882759e41947a4319&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2foptions%2farticles%2funusual-put-option-activity-microsoft-183003431.html&c=8402556341577481675&mkt=en-us)  
  <sub>Yahoo Finance, 28h ago</sub>  
  Microsoft is showing unusually heavy put option volume at a deep out-of-the-money (OTM) strike price expiring in just over one month. Are investors bullish on MSFT ahead of earnings?
- [Microsoft Stock Outlook Into 2027: Can Azure Lift MSFT Past $471.31?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efceaa648b882759e41947a4319&url=https%3a%2f%2fwww.tradingkey.com%2fanalysis%2fstocks%2fus-stocks%2f262360341-microsoft-stock-outlook-into-2027-msft-471-31-resistance-451-24-pivot-azure-growth-170-billion-capex-fq2-earnings-scorecard-december-24-2026-tradingkey&c=8861858410928558273&mkt=en-us)  
  <sub>tradingkey, 20h ago</sub>  
  Microsoft closed at $460.21 after a 9% rebound in a week. MSFT holds $451.24 and faces $465.74 before January's Azure results.
- [Microsoft CEO Satya Nadella Just Issued a Bleak Warning on the State of Cybersecurity in the World of Artificial Intelligence. He's Now Calling on the Frontier Models to Do More.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efceaa648b882759e41947a4319&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f24%2fmicrosoft-ceo-satya-nadella-just-issued-a-bleak-warning-on-the-state-of-cybersecurity-in-the-world-of-artificial-intelligence-he-s-now-calling-on-the-frontier-models-to-do-more%2f&c=11509097923226237741&mkt=en-us)  
  <sub>The Motley Fool, 14h ago</sub>  
  In a post on X, Microsoft CEO Satya Nadella acknowledged just how difficult the atmosphere has become amid artificial intelligence-driven cyberattacks.
- [Microsoft and Alphabet Have 6 Trading Days to Avoid Their First Losing Year Since 2022](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efceaa648b882759e41947a4319&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fmicrosoft-alphabet-6-trading-days-150813423.html&c=3963168899485446421&mkt=en-us)  
  <sub>Yahoo Finance, 32h ago</sub>  
  Two tech giants are posting blockbuster cloud growth, yet both are stuck in the red with the calendar running out. One is funding its AI buildout from cash, and the other is borrowing to keep pace.
- [1 Unstoppable Stock to Buy Before It Joins Apple, Nvidia, Alphabet, and Microsoft in the $3 Trillion Club](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efceaa648b882759e41947a4319&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2f1-unstoppable-stock-to-buy-before-it-joins-apple-nvidia-alphabet-and-microsoft-in-the-3-trillion-club%2far-AA2kdGf8&c=15137782166549388783&mkt=en-us)  
  <sub>The Motley Fool on MSN, 29h ago</sub>  
  This company could grow well beyond the $3 trillion club over the next few years.
- [Microsoft Plans for Office’s Future in an AI World, Microsoft Stock (NASDAQ:MSFT) Slips](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efceaa648b882759e41947a4319&url=https%3a%2f%2fwww.tipranks.com%2fnews%2fmicrosoft-plans-for-offices-future-in-an-ai-world-microsoft-stock-nasdaqmsft-slips&c=12969928145305895864&mkt=en-us)  
  <sub>TipRanks, 28h ago</sub>  
  Artificial intelligence (AI) is changing a lot about the world, and work is clearly no exception. In some cases, AI is taking the jobs outright. In others, it is a ...
- [Microsoft Stock Dips as Tech Giant Races Clock to Avoid First Losing Year Since 2022 Despite Top-Pick Calls](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efceaa648b882759e41947a4319&url=https%3a%2f%2fwww.ibtimes.com.au%2fmicrosoft-shares-race-erase-2026-loss-1881670&c=8967823812865852679&mkt=en-us)  
  <sub>International Business Times AU, 19h ago</sub>  
  Microsoft shares slipped 0.27% as the company sought to avoid its first annual loss since 2022, with investors watching year-end trading and upcoming Azure and AI spending results.
- [Microsoft's AI spending and stock pressure](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efceaa648b882759e41947a4319&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fmicrosofts-ai-spending-and-stock-pressure%2fvi-AA2g778M&c=11664506281599677577&mkt=en-us)  
  <sub>Rick Orford - Trading Stocks and Options For All on MSN, 10h ago</sub>  
  Rick Orford breaks down Microsoft's recent stock pullback, Azure demand, and heavy AI infrastructure spending. He also looks at Majorana 2 and Microsoft Discovery and what they could mean for the ...
- [How Much Stock Did Nvidia, Apple and Microsoft Buy Back in 2026?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efceaa648b882759e41947a4319&url=https%3a%2f%2fcoinpaper.com%2f41196%2fhow-much-stock-did-nvidia-apple-and-microsoft-buy-back-in-2026&c=7436400550927265624&mkt=en-us)  
  <sub>coinpaper.com, 30h ago</sub>  
  Compare Nvidia, Apple and Microsoft's stock repurchases, capital returns and share count changes to see how buybacks affect NVDA, AAPL and MSFT investors.
- [Microsoft stock forecast: Stalled rebound puts $440 support in focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efceaa648b882759e41947a4319&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4842548-microsoft-stock-forecast-stalled-rebound%2f&c=11005786184493950689&mkt=en-us)  
  <sub>tradersunion, 32h ago</sub>  
  MSFT’s rebound has stalled at resistance near $465, leaving the stock vulnerable to a decline toward support at $440–430. If the stock falls to that range, buyers could step in. A break above ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 464.45 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 456.52 (+1.7%), 50d 495.61 (-6.3%), 200d 450.46 (+3.1%); 50d above 200d
Momentum: RSI(14) 48.7 | MACD -11.634 vs signal -15.996 (histogram 4.362)
Returns: 1d +0.9% | 5d +5.7% | 1m -6.4% | 3m -10.0%
52-week range: 352.83 - 555.80 (now 55.0% of the way up)
Volatility: ATR(14) 13.52 (2.9% of price) | annualised 20d 38.0%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.45T
Valuation: trailing P/E 24.24 | forward P/E 19.19 | P/B 7.33 | PEG n/a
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
Price target: mean 635.32 (+36.8% vs last close), range 440.00 - 870.00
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

- [NVDA Stock Sees Price Target Cut, But Analyst Says Recent Valuation Compression Creates ‘Compelling Opportunity’](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efdab54452b9a3288cd280c02dc&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fnvda-stock-sees-price-target-175217589.html&c=14008580237204154891&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  Tigress Financial lowered its price target on Nvidia to $360 from $425 but maintained a ‘Strong Buy’ rating, according to The Fly.
- [Stock Market Today, Dec. 23: Nvidia Rises on Reports of $250 Billion SpaceX Chip Order](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efdab54452b9a3288cd280c02dc&url=https%3a%2f%2fwww.fool.com%2fcoverage%2fstock-market-today%2f2026%2f12%2f23%2fstock-market-today-dec-23-nvidia-rises-on-reports-of-usd250-billion-spacex-chip-order%2f&c=9349567933843559903&mkt=en-us)  
  <sub>The Motley Fool, 24h ago</sub>  
  On Dec. 23, 2026, Nvidia shares climbed as easing export-ban worries and fresh AI-chip demand headlines lifted the stock.
- [Nvidia: One Man's Infidelity Nightmare, Your Christmas Present](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efdab54452b9a3288cd280c02dc&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979793-nvidia-one-mans-infidelity-nightmare-your-christmas-present&c=1266597251634092678&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  NVDA is currently an attractive opportunity because of the storms surrounding the company. The underlying strength of NVDA means it can weather the current storm and reward shareholders. The depressed ...
- [Nvidia CEO Jensen Huang delivers stunning 'I let you down' apology to employees. How to play NVDA stock here.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efdab54452b9a3288cd280c02dc&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fnvidia-ceo-jensen-huang-delivers-stunning-i-let-you-down-apology-to-employees-how-to-play-nvda-stock-here%2far-AA2kgNf1&c=11506899725839981447&mkt=en-us)  
  <sub>Barchart on MSN, 11h ago</sub>  
  Nvidia’s (NVDA) biggest challenge may no longer be making enough chips. It may be convincing employees, investors, and regulators that the company is being run with the same discipline that made it ...
- [What's going on with NVIDIA stock Thursday?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efdab54452b9a3288cd280c02dc&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fwhat-s-going-on-with-nvidia-stock-thursday%2far-AA2kgteQ&c=7687566204009671257&mkt=en-us)  
  <sub>Benzinga on MSN, 11h ago</sub>  
  NVIDIA Corporation (NASDAQ:NVDA) stock edged lower in Thursday’s premarket trading after surging 4.36% on Wednesday, as investors weighed a report that SpaceX could buy about $250 billion of NVIDIA ...
- [Wall Street Keeps Cutting Nvidia's Price Target. So Why Are Analysts Still Recommending the Stock?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efdab54452b9a3288cd280c02dc&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f24%2fwall-street-keeps-cutting-nvidia-s-price-target-so-why-are-analysts-still-recommending-the-stock%2f&c=9798931756927173910&mkt=en-us)  
  <sub>The Motley Fool, 8h ago</sub>  
  You can see why: If Nvidia reaches the lower of those two price targets, investors buying the stock at Monday's closing price of roughly $141 would stand to gain about 27%. The analysts may not be as ...
- [Michael Burry Goes Long AVGO After Quick NVDA Exit: Says Broadcom Is ‘A Natural Winner’ As Nvidia Reign Fades](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efdab54452b9a3288cd280c02dc&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fbig-short-investor-michael-burry-goes-long-avgo-after-quick-nvda-exit-says-broadcom-is-a-natural-winner-as-nvidia-reign-fades%2fcNdK6QjRa7c&c=1334697452132902174&mkt=en-us)  
  <sub>Stocktwits, 23h ago</sub>  
  The investor noted that Broadcom “is entering a revenue hypergrowth phase” and that he owns both common stock and long-term equity anticipation securities (LEAP) “in decent size, not yet a full ...
- [Here's the Price at Which Nvidia Stock Becomes a Screaming Buy for 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efdab54452b9a3288cd280c02dc&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fhere-s-the-price-at-which-nvidia-stock-becomes-a-screaming-buy-for-2027%2far-AA2kgX9o&c=11037249525915218210&mkt=en-us)  
  <sub>The Motley Fool on MSN, 10h ago</sub>  
  The scandal is loud, but the business keeps humming.
- [Nvidia: Here's Why You Should By The Dip (Rating Downgrade)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efdab54452b9a3288cd280c02dc&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980181-nvidia-heres-why-you-should-by-the-dip&c=18290077160077674718&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  Nvidia Corporation remains a Buy: at 8x FY2028 consensus earnings, market fears appear overstated despite Jensen Huang’s return as CEO. Q3 revenue rose 103% to $115.8 billion; Vera Rubin shipments and ...
- [‘I Remain Long-Term Bearish on the Company’s Earnings,’ Says Michael Burry. NVIDIA Just Rose 3% as Tigress Still Sees 160% Upside](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2efdab54452b9a3288cd280c02dc&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f23%2fi-remain-long-term-bearish-on-the-companys-earnings-says-michael-burry-nvidia-just-rose-3-as-tigress-still-sees-160-upside%2f&c=15477258308794348841&mkt=en-us)  
  <sub>24/7 Wall St., 28h ago</sub>  
  Michael Burry bought NVIDIA calls, dumped them five days later, and says he still distrusts the earnings. Now a credit downgrade, a leadership shake-up, and a bullish analyst are pulling investors in ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 141.75 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 137.58 (+3.0%), 50d 167.21 (-15.2%), 200d 198.07 (-28.4%); 50d below 200d
Momentum: RSI(14) 47.3 | MACD -7.658 vs signal -11.137 (histogram 3.479)
Returns: 1d +0.7% | 5d +2.9% | 1m -8.8% | 3m -37.0%
52-week range: 119.22 - 239.24 (now 18.8% of the way up)
Volatility: ATR(14) 8.51 (6.0% of price) | annualised 20d 70.1%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.40T
Valuation: trailing P/E 15.23 | forward P/E 8.53 | P/B 12.79 | PEG n/a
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
Consensus: buy (mean 1.66 on a 1=strong buy to 5=strong sell scale, 59 analysts)
Ratings: 11 strong buy, 40 buy, 12 hold, 2 sell, 0 strong sell
Price target: mean 233.39 (+64.6% vs last close), range 135.00 - 360.00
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
Last 180 days: bought 2,236,134 shares in 18 transaction(s) | sold 4,358,102 shares in 8
Net: -2,121,968 shares (-0.2% of insider holdings) | insiders hold 973,199,936 shares
Distinct insiders: 0 buying, 3 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-12-14 TETER TIMOTHY S (General Counsel): 30,463 shares, 3.92M
  - 2026-12-07 DABIRI JOHN O (Director): 439 shares, 56.95K
  - 2026-11-19 TETER TIMOTHY S (General Counsel): 30,000 shares, 4.54M
  - 2026-09-21 TETER TIMOTHY S (General Counsel): 30,460 shares, 6.79M
(9 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.44 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 40.24 (-2.0%), 50d 40.02 (-1.5%), 200d 42.57 (-7.4%); 50d below 200d
Momentum: RSI(14) 46.9 | MACD -0.363 vs signal -0.200 (histogram -0.164)
Returns: 1d +0.4% | 5d -1.9% | 1m -2.2% | 3m +1.6%
52-week range: 35.29 - 63.98 (now 14.5% of the way up)
Volatility: ATR(14) 0.94 (2.4% of price) | annualised 20d 25.2%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 173.65B
Valuation: trailing P/E 9.98 | forward P/E 11.23 | P/B 5.31 | PEG n/a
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
Price target: mean 44.95 (+14.0% vs last close), range 38.42 - 62.43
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

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming NVO)

### Procter & Gamble (PG) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Procter & Gamble Is Up Nearly 26% This Year and Has Raised Its Dividend for 70 Straight Years](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0bce854c6d948d78596099b604&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fprocter-gamble-nearly-26-raised-124722671.html&c=3678858873151635279&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  P&G keeps handing shareholders bigger checks, but each raise is smaller than the last, and oil prices are squeezing margins. Can the cash engine behind America's most reliable dividend keep up, or is ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 175.63 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 174.08 (+0.9%), 50d 168.67 (+4.1%), 200d 151.89 (+15.6%); 50d above 200d
Momentum: RSI(14) 61.3 | MACD 1.627 vs signal 1.980 (histogram -0.353)
Returns: 1d +0.3% | 5d +2.2% | 1m +1.8% | 3m +20.1%
52-week range: 138.04 - 177.08 (now 96.3% of the way up)
Volatility: ATR(14) 2.48 (1.4% of price) | annualised 20d 11.3%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 407.08B
Valuation: trailing P/E 26.33 | forward P/E 23.61 | P/B 7.49 | PEG n/a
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
Price target: mean 181.39 (+3.3% vs last close), range 151.00 - 205.00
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

- [RY Breaks Below $189.20 Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0105764b558baa431e86fecf86&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f10%2fUnderstanding_Momentum_Shifts_in_RY_122326081803_1798075084.html&c=15244048975659407788&mkt=en-us)  
  <sub>Stock Traders Daily, 21h ago</sub>  
  RY broke below long-term support at $189.20 on Dec 9; that level now acts as resistance. Mixed signals across timeframes. Dec 23 analysis.
- [Royal Bank of Canada](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0105764b558baa431e86fecf86&url=https%3a%2f%2fmarkets.financialcontent.com%2fstartribune%2fquote%2fny%3ary&c=17694635556520958713&mkt=en-us)  
  <sub>markets.financialcontent, 26h ago</sub>  
  Yes. Royal Bank of Canada is publicly traded on the New York Stock Exchange. What exchange does Royal Bank of Canada trade on? Royal Bank of Canada trades on the New York Stock Exchange. What is the ...
- [RY:CA - Royal Bank of Canada Dividend Yield](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0105764b558baa431e86fecf86&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fRY%3aCA%2fdividends%2fyield&c=10459320434720990683&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 183.16 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 183.67 (-0.3%), 50d 193.00 (-5.1%), 200d 193.31 (-5.2%); 50d below 200d
Momentum: RSI(14) 44.3 | MACD -3.459 vs signal -4.040 (histogram 0.582)
Returns: 1d +0.4% | 5d +2.5% | 1m -3.2% | 3m -9.3%
52-week range: 157.85 - 217.87 (now 42.2% of the way up)
Volatility: ATR(14) 3.03 (1.7% of price) | annualised 20d 18.9%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 252.01B
Valuation: trailing P/E 16.01 | forward P/E 14.38 | P/B 2.66 | PEG n/a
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
Price target: mean 202.06 (+10.3% vs last close), range 181.50 - 222.34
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

- [Teva Pharmaceutical Industries stock: Labor dispute halts drug work](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f062ba849b986f3b9ae058821a2&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2fteva-pharmaceutical-industries-stock-labor-dispute-halts-drug-work%2f70697570&c=9675787230231310565&mkt=en-us)  
  <sub>Ad Hoc News, 30h ago</sub>  
  Teva Pharmaceutical Industries stock faces a widening labor dispute in Israel after workers halted parts of production, packaging and research activity. The Jerusalem Post reported on Tuesday, ...
- [Investec raises Cipla share price target by 20%; Here's what will drive growth going forward](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f062ba849b986f3b9ae058821a2&url=https%3a%2f%2fwww.cnbctv18.com%2fmarket%2fcipla-share-price-target-raised-20-percent-by-investec-buy-key-growth-drivers-ahead-explained-20059966.htm&c=16404125101753804032&mkt=en-us)  
  <sub>CNBCTV18, 19h ago</sub>  
  Investec also sees potential from generic Flovent HFA, which was launched by Teva in two of the three strengths sourced from Cipla. The firm estimates that the product could contribute $15–20 million ...
- [Teva Pharmaceutical Industries (NYSE:TEVA) Workers Threaten A Total Shutdown](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f062ba849b986f3b9ae058821a2&url=https%3a%2f%2fkalkinemedia.com%2fus%2fstocks%2fhealthcare%2fteva-pharmaceutical-industries-nyseteva-workers-threaten-a-total-shutdown&c=6907390196977171453&mkt=en-us)  
  <sub>Kalkine Media, 29h ago</sub>  
  Teva Pharmaceutical Industries (NYSE:TEVA) workers disrupted operations and threatened a full shutdown over plans to close generic research labs.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.54 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 39.41 (+2.9%), 50d 40.56 (-0.0%), 200d 35.96 (+12.8%); 50d above 200d
Momentum: RSI(14) 54.7 | MACD -0.064 vs signal -0.347 (histogram 0.283)
Returns: 1d -0.0% | 5d +3.1% | 1m +1.1% | 3m +3.5%
52-week range: 28.35 - 44.50 (now 75.5% of the way up)
Volatility: ATR(14) 1.19 (2.9% of price) | annualised 20d 28.7%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 47.31B
Valuation: trailing P/E 92.15 | forward P/E 12.99 | P/B 5.93 | PEG n/a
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
Price target: mean 50.54 (+24.7% vs last close), range 42.12 - 57.00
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

- [Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f09f97642a594c316d440fb084e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2ftm-stock&c=6334363446814354662&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares) stock price, chart, historical prices and key figures from Markets Insider.
- [Nissan revives merger talks with Honda, explores Toyota hybrid technology tie-up; shares jump over 14%: Report](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f09f97642a594c316d440fb084e&url=https%3a%2f%2fwww.fortuneindia.com%2fauto%2fnissan-revives-merger-talks-with-honda-explores-toyota-hybrid-technology-tie-up-shares-jump-over-14-report%2f177725&c=2982974049609656008&mkt=en-us)  
  <sub>Fortune India, 18h ago</sub>  
  Investors responded positively to the developments, with Nissan’s shares jumping as much as 14.55% to ¥292.80 on the Tokyo Stock Exchange on Thursday. The stock was on track for its biggest one-day ...
- [Nissan opens engine talks with Toyota in Japan, weighs stake](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f09f97642a594c316d440fb084e&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2farticles%2fnissan-opens-engine-talks-toyota-205126049.html&c=15574216506041278020&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  Toyota Motor (TYO: 7203) and Nissan Motor (TYO: 7201) have started negotiating a partnership on engines, and Nissan is considering letting Toyota take a stake in the company, the Yomiuri Shimbun ...
- [Nissan Shares Surge Nearly 15% Amid Toyota Engine Talks: Reuters](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f09f97642a594c316d440fb084e&url=https%3a%2f%2fwww.autocarpro.in%2fnews%2fnissan-shares-surge-nearly-15-percent-amid-toyota-engine-talks-reuters-136791&c=16486255499966280898&mkt=en-us)  
  <sub>Autocar Professional, 23h ago</sub>  
  Reports of potential engine cooperation and hybrid supply discussions with Toyota lifted Nissan stock from recent lows, though both automakers have disputed capital-stake speculation.
- [Nissan shares surge most in 2 years on reports of Toyota tie-up talks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f09f97642a594c316d440fb084e&url=https%3a%2f%2fwww.charlotteobserver.com%2fnews%2fbusiness%2farticle318711495.html&c=16813563337341308990&mkt=en-us)  
  <sub>Charlotte Observer, 27h ago</sub>  
  Shares in Nissan surged almost 15% on Thursday, poised for their steepest gain in two years, on reports it was in tie-up talks with fellow Japanese automaker Toyota on engines.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 220.31 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 212.35 (+3.7%), 50d 207.60 (+6.1%), 200d 194.55 (+13.2%); 50d above 200d
Momentum: RSI(14) 61.4 | MACD 2.531 vs signal 1.531 (histogram 1.000)
Returns: 1d -0.8% | 5d +8.9% | 1m +4.9% | 3m +15.7%
52-week range: 166.50 - 248.29 (now 65.8% of the way up)
Volatility: ATR(14) 4.36 (2.0% of price) | annualised 20d 29.5%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 258.49B
Valuation: trailing P/E 10.05 | forward P/E 13.96 | P/B 17.53 | PEG n/a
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
Price target: mean 238.08 (+8.1% vs last close), range 230.00 - 253.00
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

- [Are You Overpaying For ExxonMobil Stock Versus Its Rivals?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0cdd7f48f6adc1230325b5fd46&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2foverpaying-exxonmobil-stock-versus-rivals-162009289.html&c=7669061776096998870&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  ExxonMobil stock has slipped since its late-October high, yet among six oil and fuel companies it still costs the most for its earnings. On sales growth and profit margin, though, Exxon sits in the ...
- [Exxon Mobil (XOM) share price](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0cdd7f48f6adc1230325b5fd46&url=https%3a%2f%2feconomictimes.indiatimes.com%2fmarkets%2fus-stocks%2fexxonmobil-holdings-corporation%2fxom&c=7725295780730614059&mkt=en-us)  
  <sub>The Economic Times, 9h ago</sub>  
  Exxon Mobil Corporation, stylized as ExxonMobil, is an American multinational oil and gas corporation headquartered in Irving, Texas. It is the largest direct descendant of John D. Rockefeller's ...
- [ExxonMobil Holdings Corp (XOM)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0cdd7f48f6adc1230325b5fd46&url=https%3a%2f%2fwww.fidelity.co.uk%2ffactsheet-data%2ffactsheet%2fUS30233Q1085-exxonmobil-holdings-corporation%2fkey-statistics&c=1345826453956409464&mkt=en-us)  
  <sub>Fidelity International, 18h ago</sub>  
  ExxonMobil is an integrated oil and gas company that explores for, produces, and refines oil worldwide. In 2025, it produced 3.3 million barrels of liquids and 8.4 billion cubic feet of natural gas ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 159.74 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 157.75 (+1.3%), 50d 166.04 (-3.8%), 200d 157.69 (+1.3%); 50d above 200d
Momentum: RSI(14) 51.3 | MACD -2.232 vs signal -3.162 (histogram 0.930)
Returns: 1d +0.4% | 5d +6.4% | 1m +1.0% | 3m -0.5%
52-week range: 118.49 - 187.25 (now 60.0% of the way up)
Volatility: ATR(14) 3.32 (2.1% of price) | annualised 20d 28.5%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 651.62B
Valuation: trailing P/E 16.15 | forward P/E 13.11 | P/B 2.45 | PEG n/a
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
Price target: mean 183.57 (+14.9% vs last close), range 162.00 - 213.00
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

- [Soybean futures rise as outlook for South American weather turns adverse for crops](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f27bdd14d9c9255f7b4ba82adcd&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fsoybean-futures-rise-as-outlook-for-south-american-weather-turns-adverse-for-crops%2far-AA2kegSF&c=2010064326402976965&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 23h ago</sub>  
  U.S. soybean futures on Wednesday recouped some of the previous session's large losses, rising on forecasts for hot and dry weather in Brazil and other South American growing areas that could boost ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.82 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 26.21 (-1.5%), 50d 26.61 (-3.0%), 200d 27.43 (-5.9%); 50d below 200d
Momentum: RSI(14) 40.0 | MACD -0.237 vs signal -0.223 (histogram -0.014)
Returns: 1d -0.0% | 5d -0.9% | 1m -1.8% | 3m -9.5%
52-week range: 25.49 - 29.49 (now 8.2% of the way up)
Volatility: ATR(14) 0.25 (1.0% of price) | annualised 20d 12.7%
Volume: 0.03x the 20-day average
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
Three-year record: +10.9% a year | beta to the market 0.35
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 27.60M | fund size: 712.63M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [DBC - Invesco DB Commodity Index Tracking Fund ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f24d0c6469fa92c56e920afb23f&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fDBC%2fdividends%2fdividend-growth&c=12110796109242175452&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.33 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 29.16 (-2.9%), 50d 30.74 (-7.9%), 200d 30.19 (-6.2%); 50d above 200d
Momentum: RSI(14) 34.8 | MACD -0.568 vs signal -0.589 (histogram 0.020)
Returns: 1d -0.4% | 5d -3.0% | 1m -2.4% | 3m -13.2%
52-week range: 22.36 - 34.10 (now 50.8% of the way up)
Volatility: ATR(14) 0.42 (1.5% of price) | annualised 20d 18.7%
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
Three-year record: +13.1% a year | beta to the market 1.09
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 36d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 111.40M | fund size: 3.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How Does the iShares J.P. Morgan USD Emerging Markets Bond ETF (NASDAQ:EMB) Generate Monthly Income?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f23726b42cda2a1948065592323&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2fhow-does-the-ishares-jp-morgan-usd-emerging-markets-bond-etf-nasdaqemb-generate-monthly-income&c=12503891271827042512&mkt=en-us)  
  <sub>kalkine, 24h ago</sub>  
  The iShares J.P. Morgan USD Emerging Markets Bond ETF (NASDAQ:EMB) invests in Debt from developing economies that is issued in U.S. dollars. The fund seeks to track an index of such bonds and pays ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.94 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 90.08 (-0.1%), 50d 90.89 (-1.0%), 200d 93.79 (-4.1%); 50d below 200d
Momentum: RSI(14) 43.2 | MACD -0.290 vs signal -0.327 (histogram 0.037)
Returns: 1d +0.0% | 5d -0.1% | 1m -0.5% | 3m -2.4%
52-week range: 89.69 - 97.74 (now 3.2% of the way up)
Volatility: ATR(14) 0.33 (0.4% of price) | annualised 20d 5.1%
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
Direction: money going out (1 month)
Share count change: 1 week: +0.5% (62.30M) over 7d | 1 month: -0.6% (-80.93M) over 30d | 3 months: -5.9% (-850.52M) over 90d
Shares outstanding: 149.84M | fund size: 13.48B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [3 ETFs that have paid retirees monthly since before the iPhone](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f22f46a4101953eecb7162047c1&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2f3-etfs-that-have-paid-retirees-monthly-since-before-the-iphone%2far-AA2kdBhN&c=15429357498288281912&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 26h ago</sub>  
  Quick ReadAGG and PFF have sent monthly checks since before the 2007 iPhone launch, with AGG's record reaching back to 2003.AGG pays the smallest rate at about 4%, while PFF and HYG pay about 6% but ...
- [iShares interest rate hedged high yield bond ETF declares monthly distribution of $0.4339](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f22f46a4101953eecb7162047c1&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fishares-interest-rate-hedged-high-yield-bond-etf-declares-monthly-distribution-of-0-4339%2far-AA2kdkMT&c=335046764296810062&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 32h ago</sub>  
  Day SEC Yield of 6.07% as of Dec. 21. Payable Dec 29; for shareholders of record Dec 23; ex-div Dec 23. More on iShares Interest Rate Hedged High Yield Bond ETF HYGH: Rate-Hedged High-Yield Bond ETF, ...
- [iShares iBoxx $ High Yield Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f22f46a4101953eecb7162047c1&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-high-yield-corporate-bond-etf-us4642885135&c=11187015671166576047&mkt=en-us)  
  <sub>Insider, 13h ago</sub>  
  Live iShares iBoxx $ High Yield Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [债券指数ETF-iShares iBoxx高收益公司债收涨0.11%，成交额17.75亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f22f46a4101953eecb7162047c1&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeqxv6345726.shtml&c=1489460155837222493&mkt=en-us)  
  <sub>新浪财经, 17h ago</sub>  
  12月24日，债券指数ETF-iShares iBoxx高收益公司债（HYG）收涨0.11%，报76.2美元，成交额17.75亿美元，市值187.91亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.25 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 76.23 (+0.0%), 50d 76.70 (-0.6%), 200d 78.73 (-3.1%); 50d below 200d
Momentum: RSI(14) 46.4 | MACD -0.161 vs signal -0.205 (histogram 0.044)
Returns: 1d +0.1% | 5d -0.0% | 1m -0.2% | 3m -2.1%
52-week range: 75.95 - 81.18 (now 5.8% of the way up)
Volatility: ATR(14) 0.23 (0.3% of price) | annualised 20d 3.4%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 195.60M | fund size: 14.92B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Trump turns on the Fed again, says US should have lowest interest rates in the world: 'Biggest problem we have isn't China, it's the Fed'](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1c7cbb4639b55809d09bf64294&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2ftrump-turns-on-the-fed-again-says-us-should-have-lowest-interest-rates-in-the-world-biggest-problem-we-have-isnt-china-its-the-fed%2far-AA2kfrzO&c=10313130411318420288&mkt=en-us)  
  <sub>Benzinga on MSN, 17h ago</sub>  
  President Donald Trump renewed his attack on the Federal Reserve on Wednesday, arguing that the central bank’s interest rate increases pose a bigger problem for the U.S. than China. Trump Demands ...
- [IEF - iShares 7-10 Year Treasury Bond ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1c7cbb4639b55809d09bf64294&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fIEF%2fdividends%2fdividend-growth&c=3282545584341317562&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [iShares 7-10 Year Treasury Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1c7cbb4639b55809d09bf64294&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-7-10-year-treasury-bond-etf-us4642874402&c=13676717338268924211&mkt=en-us)  
  <sub>Insider, 25h ago</sub>  
  Live iShares 7-10 Year Treasury Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [债券指数ETF-iShares Barclays 7-10年收跌0.01%，成交额6.78亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1c7cbb4639b55809d09bf64294&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeksq7538010.shtml&c=10570245830196959758&mkt=en-us)  
  <sub>新浪财经, 17h ago</sub>  
  12月24日，债券指数ETF-iShares Barclays 7-10年（IEF）收跌0.01%，报90.75美元，成交额6.78亿美元，市值450.57亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.72 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 91.15 (-0.5%), 50d 91.08 (-0.4%), 200d 92.85 (-2.3%); 50d below 200d
Momentum: RSI(14) 43.9 | MACD -0.044 vs signal 0.057 (histogram -0.101)
Returns: 1d -0.0% | 5d -0.5% | 1m -1.0% | 3m +0.8%
52-week range: 88.92 - 97.99 (now 19.9% of the way up)
Volatility: ATR(14) 0.39 (0.4% of price) | annualised 20d 6.4%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 146.00M | fund size: 13.25B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [DISV: International Small Caps With A Value Edge (Rating Upgrade)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f11827546faac6dc1ad4fb75184&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980182-disv-international-small-caps-with-a-value-edge-upgrade&c=12259152733924895963&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  DFA Dimensional International Small Cap Value ETF has outperformed SCHC by 6.35 percentage points annualized since April 2022, with lower risk metrics.
- [Small-cap ETF comparison: costs, returns, and 2027 outlook](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f11827546faac6dc1ad4fb75184&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fsmall-cap-etf-comparison-costs-210016203.html&c=10724225586787880612&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  Small caps start 2027 at a discount. One Dec 4, 2026 analysis put forward P/Es at 14.0 for the S&P SmallCap 600, against 17.1 for the S&P 500. Read more The group is also down over three months. Every ...
- [Should Goldman Sachs ActiveBeta US Small Cap Equity ETF (GSSC) be on your investing radar?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f11827546faac6dc1ad4fb75184&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fshould-goldman-sachs-activebeta-us-small-cap-equity-etf-gssc-be-on-your-investing-radar%2far-AA2kh6SK&c=1561988450880107207&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  The Goldman Sachs ActiveBeta U.S. Small Cap Equity ETF (GSSC) was launched on June 28, 2017, and is a passively managed exchange traded fund designed to offer broad exposure to the Small Cap Blend ...
- [Common mistakes to avoid when investing in small-cap ETFs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f11827546faac6dc1ad4fb75184&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fcommon-mistakes-to-avoid-when-investing-in-small-cap-etfs%2far-AA2kduek&c=4911228241825398261&mkt=en-us)  
  <sub>Kiplinger on MSN, 32h ago</sub>  
  Buying small-cap stocks via factor ETFs can help you beat the market, as long as you sidestep these pitfalls.
- [Returns Above 30%: Healthcare ETFs Outperformed AI. What to Expect in 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f11827546faac6dc1ad4fb75184&url=https%3a%2f%2fen.oninvest.com%2farticle%2freturns-above-30-healthcare-etfs-outperformed-ai-what-to-expect-in-2027&c=314433276460161489&mkt=en-us)  
  <sub>en.oninvest, 11h ago</sub>  
  U.S. small-cap companies are ending 2026 with a slight edge over their larger counterparts: the return on the Russell 2000 ETF (IWM) stood at 9.57%, while the return on the Russell 1000 ETF (IWB), ...
- [January Effect 2027: Can 19 Trading Days Call the Whole Year?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f11827546faac6dc1ad4fb75184&url=https%3a%2f%2fadmiralmarkets.com%2fanalytics%2ftraders-blog%2fjanuary-effect-2027-january-barometer&c=11463964651230748055&mkt=en-us)  
  <sub>Admiral Markets, 31h ago</sub>  
  January Effect 2027 explained: ten years of January and full-year returns, the January Barometer since 1950, small caps and why the pattern faded.
- [iShares Russell 2000 ETF (IWM)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f11827546faac6dc1ad4fb75184&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fIWM%2fseasonality%2f&c=12146252555829667385&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 268.17 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 268.50 (-0.1%), 50d 272.35 (-1.5%), 200d 280.38 (-4.4%); 50d below 200d
Momentum: RSI(14) 49.4 | MACD -2.055 vs signal -2.577 (histogram 0.522)
Returns: 1d +0.5% | 5d +1.2% | 1m +0.4% | 3m -4.9%
52-week range: 239.61 - 305.09 (now 43.6% of the way up)
Volatility: ATR(14) 4.36 (1.6% of price) | annualised 20d 19.5%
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
Weighted price target: +11.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 281.05M | fund size: 75.37B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Amplify LQD Investment Grade 12% Target Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f2127d041768e663b4276c60b88&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2flqdm&c=16328379795224335040&mkt=en-us)  
  <sub>Barron's, 31h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [iShares iBoxx $ Investment Grade Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f2127d041768e663b4276c60b88&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-investment-grade-corporate-bond-etf-us4642872422&c=7135113393734162226&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live iShares iBoxx $ Investment Grade Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares Inflation Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f2127d041768e663b4276c60b88&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDI%3aASE&c=12206206231932164450&mkt=en-us)  
  <sub>FT Markets, 27h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [iShares Interest Rate Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f2127d041768e663b4276c60b88&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDH%3aNYS&c=1322410605082203695&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [债券指数ETF-iShares iBoxx投资级公司债收涨0.11%，成交额15.7亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f2127d041768e663b4276c60b88&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeksq7539739.shtml&c=14407545720965850736&mkt=en-us)  
  <sub>新浪财经, 17h ago</sub>  
  12月24日，债券指数ETF-iShares iBoxx投资级公司债（LQD）收涨0.11%，报103.03美元，成交额15.7亿美元，市值348.45亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.03 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 103.40 (-0.4%), 50d 103.60 (-0.6%), 200d 106.30 (-3.1%); 50d below 200d
Momentum: RSI(14) 42.7 | MACD -0.130 vs signal -0.064 (histogram -0.065)
Returns: 1d +0.0% | 5d -0.4% | 1m -0.7% | 3m -0.2%
52-week range: 101.83 - 111.72 (now 12.1% of the way up)
Volatility: ATR(14) 0.42 (0.4% of price) | annualised 20d 4.9%
Volume: 0.02x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 293.50M | fund size: 30.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [RSPA: Equal Weight S&P 500 Equity And Income Strategy](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0d605c4e129f36cfbebf54c1b3&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980010-rspa-equal-weight-sp500-equity-and-income-strategy&c=15937722328552062845&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  The Invesco S&P 500 Equal Weight Income Advantage ETF combines equal-weight equity exposure with options-linked income and active allocation.
- [Futures Drift Higher, 10-Year Yield Above 5%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0d605c4e129f36cfbebf54c1b3&url=https%3a%2f%2fwww.moomoo.com%2fcommunity%2ffeed%2ffutures-drift-higher-10-year-yield-above-5-117841413210118&c=379779735411841811&mkt=en-us)  
  <sub>Moomoo, 10h ago</sub>  
  Tap the related stocks on the image above to add them to your Watchlist. Market Overview Index futures: $E-mini S&P 500 Futures (MAR7) (ESmain.US)$ 7,459.25, +0.24% (+17.75 pts), $E-mini NASDAQ 100 ...
- [Dow Jones Futures Rise: Stocks Rally On China Trade Truce; Anthropic, SpaceX, Nvidia Lead](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0d605c4e129f36cfbebf54c1b3&url=https%3a%2f%2fwww.investors.com%2fmarket-trend%2fstock-market-today%2fdow-jones-futures-us-china-trade-truce-anthropic-spacex-nvidia%2f&c=15575121879745706187&mkt=en-us)  
  <sub>Investor's Business Daily, 25h ago</sub>  
  Nvidia stock, which is a Dow Jones, S&P 500 and Nasdaq titan, rallied 4.4% to 140.81. U.S. crude oil prices fell 3.6% to $81.29 a barrel. The 10-year Treasury yield rose about 2 basis points to 5.03%.
- [Invesco S&P 500 Equal Weight ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0d605c4e129f36cfbebf54c1b3&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2finvesco-sp-500-equal-weight-etf-us46137v3574&c=5894999161258811497&mkt=en-us)  
  <sub>Insider, 13h ago</sub>  
  Live Invesco S&P 500 Equal Weight ETF price, chart, historical prices and fund holdings from Markets Insider.
- [RSP Rejected at $219.87 Resistance, $211.65 Support Next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0d605c4e129f36cfbebf54c1b3&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f21%2fPrice-Driven_Insight_from_RSP_for_Rule-Based_Strategy_122326072201_1798071722.html&c=711243501224820215&mkt=en-us)  
  <sub>Stock Traders Daily, 22h ago</sub>  
  RSP was rejected at long-term resistance of $219.87 on Dec 11 and is moving toward support at $211.65. Mixed signals across timeframes. Dec 23 analysis.
- [S&P 500 Heads Into the Santa Rally Window at a Three-Week High](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f0d605c4e129f36cfbebf54c1b3&url=https%3a%2f%2fpro.thestreet.com%2fmarket-commentary%2fsp-500-heads-into-the-santa-rally-window-at-a-three-week-high&c=17985983324889577988&mkt=en-us)  
  <sub>TheStreet Pro, 24h ago</sub>  
  The S&P 500 rose 0.8% to its highest close since December 3 as all 11 sectors gained and a late US-China truce extension added a boost. Hot core PCE and the weakest new home sales since 2022 didn’t ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 217.21 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 215.44 (+0.8%), 50d 216.45 (+0.3%), 200d 210.75 (+3.1%); 50d above 200d
Momentum: RSI(14) 54.9 | MACD -0.454 vs signal -0.840 (histogram 0.386)
Returns: 1d +0.5% | 5d +2.2% | 1m +1.5% | 3m +2.9%
52-week range: 188.07 - 223.33 (now 82.6% of the way up)
Volatility: ATR(14) 2.80 (1.3% of price) | annualised 20d 15.7%
Volume: 0.09x the 20-day average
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
Three-year record: +12.8% a year | beta to the market 0.75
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
Weighted price target: -6.7% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 155.55M | fund size: 33.79B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares 1-3 Year Treasury Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1ab71f4595a77eaf0922c87189&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-1-3-year-treasury-bond-etf-us4642874576&c=10462755531876775137&mkt=en-us)  
  <sub>Insider, 25h ago</sub>  
  Live iShares 1-3 Year Treasury Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [SHY Rejected at $81.20 Resistance, $80.88 Support Next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1ab71f4595a77eaf0922c87189&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f149%2fTrading_the_Move%2c_Not_the_Narrative%3a_SHY_Edition_122326114201_1798087322.html&c=10504315668922294964&mkt=en-us)  
  <sub>Stock Traders Daily, 18h ago</sub>  
  SHY was rejected at long-term resistance of $81.20 and is moving toward support at $80.88. Mixed signals across timeframes. Dec 23 analysis.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.11 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 81.27 (-0.2%), 50d 81.37 (-0.3%), 200d 81.82 (-0.9%); 50d below 200d
Momentum: RSI(14) 40.3 | MACD -0.070 vs signal -0.040 (histogram -0.029)
Returns: 1d +0.0% | 5d -0.3% | 1m -0.6% | 3m -0.1%
52-week range: 81.05 - 83.18 (now 2.8% of the way up)
Volatility: ATR(14) 0.11 (0.1% of price) | annualised 20d 2.4%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 209.30M | fund size: 16.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBonds 1-5 year TIPS ladder ETF declares quarterly distribution of $0.3875](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1fb1684cf69c32f0520b207c1d&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fishares-ibonds-1-5-year-tips-ladder-etf-declares-quarterly-distribution-of-03875%2far-AA2kcWMX&c=5777457402987627421&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 30h ago</sub>  
  Day SEC Yield of 4.49% as of Dec. 21. Payable Dec 29; for shareholders of record Dec 23; ex-div Dec 23. More on iShares iBonds 1-5 Year TIPS Ladder ETF Seeking Alpha’s Quant Rating on iShares iBonds 1 ...
- [iShares iBonds Oct 2032 Term TIPS ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1fb1684cf69c32f0520b207c1d&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-ibonds-oct-2032-term-tips-etf-us46438g8693&c=17347145931783899377&mkt=en-us)  
  <sub>Business Insider, 28h ago</sub>  
  Latest quote: 24.36-0.01 (-0.04%) No data available Try again later Snapshot Updated Dec 23, 2026 02:01:01 PM ET Historical Prices No data available Try again later ...
- [iShares TIPS Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1fb1684cf69c32f0520b207c1d&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dTIP&c=9593655703374961899&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [PIMCO 15+ Year U.S. TIPS Index Exchange-Traded Fund](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1fb1684cf69c32f0520b207c1d&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fpimco-15-year-us-tips-index-exchange-traded-fund-us72201r3049&c=13138878103676909192&mkt=en-us)  
  <sub>Insider, 28h ago</sub>  
  Live PIMCO 15+ Year U.S. TIPS Index Exchange-Traded Fund price, chart, historical prices and fund holdings from Markets Insider.
- [Amundi US TIPS UCITS ETF GBP Hedged Dist](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1fb1684cf69c32f0520b207c1d&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dTIPH%3aLSE%3aGBP&c=18198174482040635069&mkt=en-us)  
  <sub>FT Markets, 12h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.24 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 104.59 (-0.3%), 50d 105.25 (-1.0%), 200d 107.75 (-3.3%); 50d below 200d
Momentum: RSI(14) 40.5 | MACD -0.252 vs signal -0.221 (histogram -0.032)
Returns: 1d -0.0% | 5d -0.3% | 1m -1.2% | 3m -0.3%
52-week range: 103.90 - 111.88 (now 4.2% of the way up)
Volatility: ATR(14) 0.33 (0.3% of price) | annualised 20d 5.5%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 177.70M | fund size: 18.52B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Amplify TLT U.S. Treasury 12% Option Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1dcff841809f73a4907446723e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2famplify-tlt-us-treasury-12percent-option-income-etf-us0321085161&c=9348989439065450400&mkt=en-us)  
  <sub>Business Insider, 49h ago</sub>  
  Amplify TLT U.S. Treasury 12% Option Income ETF price chart Latest quote: 19.05-0.04 (-0.19%) No data available Try again later Snapshot Updated Dec 23, 2026 12:27:01 PM ET Historical Prices No data ...
- [How Might the Release of November PCE Figures Shape January Fed Rate Expectations for iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1dcff841809f73a4907446723e&url=https%3a%2f%2fkalkine.com.au%2fnews%2feconomic-news%2fhow-might-the-release-of-november-pce-figures-shape-january-fed-rate-expectations-for-ishares-20-year-treasury-bond-etf-nasdaqtlt&c=8805006768361296982&mkt=en-us)  
  <sub>kalkine, 23h ago</sub>  
  How Might the Release of November PCE Figures Shape January Fed Rate Expectations for iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT)?

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 79.79 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 80.75 (-1.2%), 50d 80.87 (-1.3%), 200d 83.18 (-4.1%); 50d below 200d
Momentum: RSI(14) 40.9 | MACD -0.182 vs signal 0.009 (histogram -0.191)
Returns: 1d -0.1% | 5d -1.0% | 1m -2.1% | 3m +0.6%
52-week range: 77.11 - 90.82 (now 19.5% of the way up)
Volatility: ATR(14) 0.66 (0.8% of price) | annualised 20d 11.6%
Volume: 0.05x the 20-day average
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
Three-year record: -2.6% a year | beta to the market 2.28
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 109.70M | fund size: 8.75B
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
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.67 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 30.02 (-1.1%), 50d 29.53 (+0.5%), 200d 28.42 (+4.4%); 50d above 200d
Momentum: RSI(14) 45.1 | MACD 0.093 vs signal 0.188 (histogram -0.095)
Returns: 1d -0.3% | 5d -2.2% | 1m +0.2% | 3m +3.7%
52-week range: 26.47 - 30.50 (now 79.5% of the way up)
Volatility: ATR(14) 0.18 (0.6% of price) | annualised 20d 11.7%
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
Share count change: 1 week: +2.0% (9.32M) over 7d | 1 month: +0.8% (3.89M) over 30d | 3 months: +56.3% (175.13M) over 90d
Shares outstanding: 16.38M | fund size: 486.15M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 4 headline(s), none naming UUP)

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Both European Indexes Rose 0.3%. The Two-Year Gap Is 55 Points.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1480494ae7ad14c1f704c1c07c&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fboth-european-indexes-rose-0-point-3-percent-the-two-year-gap-is-55-points-2612%2f&c=7373983674530546948&mkt=en-us)  
  <sub>ainvest, 8h ago</sub>  
  The CAC 40 and IBEX 35 both rose about 0.3% on Christmas Eve, but their two-year price-return gap hit 55 percentage points.
- [欧洲ETF-Vanguard MSCI收涨0.74%，成交额1.66亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f1480494ae7ad14c1f704c1c07c&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeqyn7409824.shtml&c=11818478407323107537&mkt=en-us)  
  <sub>新浪财经, 17h ago</sub>  
  12月24日，欧洲ETF-Vanguard MSCI（VGK）收涨0.74%，报84.64美元，成交额1.66亿美元，市值297.69亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 85.35 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 84.84 (+0.6%), 50d 86.26 (-1.1%), 200d 87.54 (-2.5%); 50d below 200d
Momentum: RSI(14) 51.8 | MACD -0.670 vs signal -0.814 (histogram 0.144)
Returns: 1d +0.8% | 5d +2.4% | 1m +0.7% | 3m -3.7%
52-week range: 79.18 - 93.19 (now 44.0% of the way up)
Volatility: ATR(14) 1.00 (1.2% of price) | annualised 20d 16.6%
Volume: 0.06x the 20-day average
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
Three-year record: +13.1% a year | beta to the market 0.85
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
Ratings by weight: buy 80.1% | hold 19.9% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +23.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 282.09M | fund size: 24.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard FTSE Emerging Markets ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f17c1464e308f618d41378e7dbe&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvanguard-ftse-emerging-markets-index-fund-etf-shares-us9220428588&c=16767634429554103983&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live Vanguard FTSE Emerging Markets ETF price, chart, historical prices and fund holdings from Markets Insider.
- [新兴市场ETF-Vanguard MSCI收涨0.02%，成交额9.94亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f17c1464e308f618d41378e7dbe&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeksq7533761.shtml&c=432860426408262683&mkt=en-us)  
  <sub>新浪财经, 17h ago</sub>  
  12月24日，新兴市场ETF-Vanguard MSCI（VWO）收涨0.02%，报52.36美元，成交额9.94亿美元，市值1134亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [新兴市场ETF-Vanguard MSCI开盘下跌1.01%，报51.82美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f17c1464e308f618d41378e7dbe&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-23%2fdetail-inkfctuq1541490.d.html%3fvt%3d4&c=12962579301713148183&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  新兴市场ETF-Vanguard MSCI（VWO）周三美股开盘下跌1.01%，报51.82美元。新兴市场ETF-Vanguard MSCI当前市值约为1100.72亿美元。此前一个交易日，新兴市场ETF-Vanguard MSCI收盘下跌1.08%，报52.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.51 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 53.49 (-1.8%), 50d 54.85 (-4.3%), 200d 57.79 (-9.1%); 50d below 200d
Momentum: RSI(14) 43.4 | MACD -0.699 vs signal -0.727 (histogram 0.028)
Returns: 1d +0.3% | 5d -2.6% | 1m -0.7% | 3m -12.7%
52-week range: 50.62 - 61.44 (now 17.5% of the way up)
Volatility: ATR(14) 0.90 (1.7% of price) | annualised 20d 23.3%
Volume: 0.04x the 20-day average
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
Three-year record: +12.2% a year | beta to the market 0.77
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
Weighted price target: +63.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 1.42B | fund size: 74.47B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Argentina ETF (ARGT)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f83bd984f4ca732928cca15224a&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fARGT%2fnews%2f&c=12213296638074623026&mkt=en-us)  
  <sub>Yahoo Finance, 24h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 74.46 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 70.53 (+5.6%), 50d 74.48 (-0.0%), 200d 87.79 (-15.2%); 50d below 200d
Momentum: RSI(14) 60.3 | MACD 0.019 vs signal -0.996 (histogram 1.015)
Returns: 1d +1.4% | 5d +4.1% | 1m +12.3% | 3m -16.0%
52-week range: 64.56 - 102.94 (now 25.8% of the way up)
Volatility: ATR(14) 1.72 (2.3% of price) | annualised 20d 21.6%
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
Three-year record: +13.4% a year | beta to the market 0.13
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
Weighted price target: +52.0% above the current prices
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
Share count change: 1 week: -6.2% (-34.65M) over 7d | 1 month: -25.7% (-182.85M) over 30d | 3 months: -19.4% (-127.07M) over 90d
Shares outstanding: 7.08M | fund size: 527.36M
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
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 113.21 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 111.42 (+1.6%), 50d 113.15 (+0.1%), 200d 121.26 (-6.6%); 50d below 200d
Momentum: RSI(14) 53.1 | MACD 0.125 vs signal -0.290 (histogram 0.415)
Returns: 1d +0.9% | 5d +2.5% | 1m +7.5% | 3m -7.8%
52-week range: 101.51 - 137.69 (now 32.3% of the way up)
Volatility: ATR(14) 2.23 (2.0% of price) | annualised 20d 30.8%
Volume: 1.17x the 20-day average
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
Three-year record: +26.1% a year | beta to the market 0.90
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
Weighted price target: +29.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 2.55M | fund size: 288.69M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming EIS)

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Poland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f812df14e899b8c79e21442ee5f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-poland-etf-us46429b6065&c=14039527490846282493&mkt=en-us)  
  <sub>Insider, 29h ago</sub>  
  Live iShares MSCI Poland ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.49 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 40.34 (+0.4%), 50d 42.12 (-3.9%), 200d 41.17 (-1.6%); 50d above 200d
Momentum: RSI(14) 48.7 | MACD -0.705 vs signal -0.857 (histogram 0.152)
Returns: 1d +0.9% | 5d +3.4% | 1m -1.0% | 3m -9.7%
52-week range: 34.48 - 45.76 (now 53.3% of the way up)
Volatility: ATR(14) 0.73 (1.8% of price) | annualised 20d 28.4%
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
Three-year record: +25.8% a year | beta to the market 0.89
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
Share count change: 1 week: -2.5% (-33.33M) over 7d | 1 month: +24.3% (253.52M) over 30d | 3 months: +71.6% (541.09M) over 90d
Shares outstanding: 32.02M | fund size: 1.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [澳大利亚ETF-iShares MSCI收涨1.24%，成交额6613.4万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6b69f246ae8804441b8a3f0fc8&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeqye1273567.shtml&c=18261156106519636189&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月24日，澳大利亚ETF-iShares MSCI（EWA）收涨1.24%，报26.99美元，成交额6613.4万美元，市值11.98亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.16 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 27.42 (-1.0%), 50d 28.25 (-3.9%), 200d 28.78 (-5.6%); 50d below 200d
Momentum: RSI(14) 46.7 | MACD -0.478 vs signal -0.494 (histogram 0.016)
Returns: 1d +0.6% | 5d +4.3% | 1m -0.5% | 3m -4.5%
52-week range: 25.60 - 30.43 (now 32.2% of the way up)
Volatility: ATR(14) 0.40 (1.5% of price) | annualised 20d 23.5%
Volume: 0.08x the 20-day average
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
Three-year record: +6.8% a year | beta to the market 0.96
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 63.60M | fund size: 1.73B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Canada ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6984174289988e73607981157d&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-canada-etf-us4642865095&c=5831857821723746335&mkt=en-us)  
  <sub>Business Insider, 50h ago</sub>  
  Latest quote: 57.71 +0.53 (+0.92%) No data available Try again later Snapshot Updated Dec 23, 2026 03:22:01 PM ET Historical Prices No data available Try again later ...
- [Canada’s GDP rebounds 0.2% in October, but November estimate points to slowdown](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6984174289988e73607981157d&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fcanada-s-gdp-rebounds-02-in-october-but-november-estimate-points-to-slowdown%2far-AA2kcupQ&c=18348651190859740801&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 32h ago</sub>  
  Canada's real GDP increased 0.2% in October, bouncing back from a contraction of 0.3% in September. Mining, quarrying, and oil and gas extraction rose 3.2%, led by a 4% increase in oil and gas ...
- [从成都到巴黎 一家中国电竞俱乐部何以聚集各国青年？](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6984174289988e73607981157d&url=https%3a%2f%2ffinance.sina.com.cn%2froll%2f2026-12-24%2fdoc-inkffncu1260460.shtml&c=11073935987987282228&mkt=en-us)  
  <sub>新浪财经, 15h ago</sub>  
  中新网成都12月24日电 题：从成都到巴黎 一家中国电竞俱乐部何以聚集各国青年？ 作者 袁牟知博 Gwen是法国人。2026年8月，巴黎。2026年电竞俱乐部世界杯(EWC)迎来最后一个项目《赛道狂飙》。中国电竞俱乐部AG电竞旗下赛事品牌AG.AL能否刷新赛事历史、捧起总冠军奖杯，悬念全系于Gwen一人。 开局一路领先，率先拿到赛点，随后冲击受挫，最后一击强势夺冠，Gwen为AG.AL拿下1000 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.12 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 57.48 (+1.1%), 50d 58.82 (-1.2%), 200d 58.69 (-1.0%); 50d above 200d
Momentum: RSI(14) 53.5 | MACD -0.390 vs signal -0.569 (histogram 0.179)
Returns: 1d +0.7% | 5d +3.7% | 1m +3.0% | 3m -2.5%
52-week range: 53.21 - 62.64 (now 52.0% of the way up)
Volatility: ATR(14) 0.78 (1.3% of price) | annualised 20d 17.1%
Volume: 0.01x the 20-day average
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
Three-year record: +18.2% a year | beta to the market 0.71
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
Weighted price target: +8.3% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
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
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.40 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 50.47 (+1.8%), 50d 51.09 (+0.6%), 200d 51.18 (+0.4%); 50d below 200d
Momentum: RSI(14) 56.7 | MACD -0.268 vs signal -0.432 (histogram 0.163)
Returns: 1d +0.8% | 5d +6.1% | 1m +2.9% | 3m -0.2%
52-week range: 46.79 - 54.72 (now 58.1% of the way up)
Volatility: ATR(14) 0.75 (1.5% of price) | annualised 20d 20.4%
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
Three-year record: +11.4% a year | beta to the market 1.10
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
Weighted price target: +6.1% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 7.65M | fund size: 393.21M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWD)

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Germany ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f5ce928416db482b6699a7ee816&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fequities%2ftearsheet%2fsummary%3fs%3dEWG%3aNYS&c=12865071625325018980&mkt=en-us)  
  <sub>FT Markets, 27h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [iShares MSCI Germany ETF (EWG)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f5ce928416db482b6699a7ee816&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWG%2flatest-news%2f&c=16070724648431958557&mkt=en-us)  
  <sub>Yahoo Finance, 24h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [德国ETF-iShares MSCI收涨0.97%，成交额2484.57万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f5ce928416db482b6699a7ee816&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeqyt7114634.shtml&c=11323042087593326701&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月24日，德国ETF-iShares MSCI（EWG）收涨0.97%，报40.69美元，成交额2484.57万美元，市值19.53亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.17 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 40.10 (+2.7%), 50d 41.03 (+0.3%), 200d 41.79 (-1.5%); 50d below 200d
Momentum: RSI(14) 58.2 | MACD -0.218 vs signal -0.423 (histogram 0.205)
Returns: 1d +1.2% | 5d +4.9% | 1m +2.8% | 3m -2.6%
52-week range: 38.08 - 44.59 (now 47.5% of the way up)
Volatility: ATR(14) 0.54 (1.3% of price) | annualised 20d 17.7%
Volume: 0.07x the 20-day average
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
Three-year record: +13.2% a year | beta to the market 0.90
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
Weighted price target: +17.7% above the current prices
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
Shares outstanding: 79.50M | fund size: 3.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Italy ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f625b2444749a79922b2db40df2&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fewi&c=10563642463261866545&mkt=en-us)  
  <sub>Barron's, 46h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.06 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 55.03 (+1.9%), 50d 55.88 (+0.3%), 200d 58.18 (-3.6%); 50d below 200d
Momentum: RSI(14) 54.9 | MACD -0.359 vs signal -0.577 (histogram 0.218)
Returns: 1d +0.9% | 5d +4.8% | 1m +2.2% | 3m -7.2%
52-week range: 50.70 - 63.35 (now 42.4% of the way up)
Volatility: ATR(14) 0.82 (1.5% of price) | annualised 20d 22.5%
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
Three-year record: +22.0% a year | beta to the market 0.89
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
Ratings by weight: buy 90.8% | hold 9.2% | sell 0.0% (mean 2.04 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 8.55M | fund size: 479.31M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wall Street eyes Santa rally as Taiwan stocks lag behind South Korea, Japan and China](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f55bc4d4a8f81ffe283ac0e12ad&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fwall-street-eyes-santa-rally-as-taiwan-stocks-lag-behind-south-korea-japan-and-china%2far-AA2kfnkK&c=5847710162906034398&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 15h ago</sub>  
  U.S. benchmark indexes are poised to end the week higher ahead of the Christmas holidays.
- [Japan's stocks aren't oversold. The index that fell 15.7% is the one built on two chip names](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f55bc4d4a8f81ffe283ac0e12ad&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fjapans-stocks-are-not-oversold-the-index-that-fell-15-point-7-percent-is-the-one-built-on-two-chip-names-2612%2f&c=8766483908839295084&mkt=en-us)  
  <sub>ainvest, 26h ago</sub>  
  Japan's weakness is concentrated in the price-weighted Nikkei 225, where Advantest and Tokyo Electron accounted for 88% of the December 22 drop.
- [Ondo's Japan ETF Deal Has a $500 Billion Partner and No Product Yet](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f55bc4d4a8f81ffe283ac0e12ad&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fondos-japan-etf-deal-has-a-500-billion-partner-and-no-product-yet-2612%2f&c=1523096360417806070&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  Ondo Finance signed an exploratory MOU with Asset Management One, a $500 billion manager, to tokenize Japanese ETFs for investors outside Japan and the U.S.
- [iShares MSCI Japan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f55bc4d4a8f81ffe283ac0e12ad&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dEWJ%3aPCQ%3aUSD&c=10615376893919317408&mkt=en-us)  
  <sub>Financial Times, 26h ago</sub>  
  The investment seeks to track the investment results of the MSCI Japan Index. The fund generally will invest at least 80% of its assets in the component securities of its underlying index and in ...
- [Japan services PPI rises 3.7% y/y in November, slowest pace since August](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f55bc4d4a8f81ffe283ac0e12ad&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fjapan-services-ppi-rises-37-yy-in-november-slowest-pace-since-august%2far-AA2keD74&c=13286851418020993648&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 17h ago</sub>  
  Japan’s Services Producer Price Index rose 3.7% Y/Y in November 2026, slowing from a 4.2% gain in October and missing consensus estimates of 4.0%, according to Bank of Japan data released Thursday.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.74 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 88.98 (+0.8%), 50d 90.56 (-0.9%), 200d 91.95 (-2.4%); 50d below 200d
Momentum: RSI(14) 52.3 | MACD -0.374 vs signal -0.767 (histogram 0.393)
Returns: 1d -0.1% | 5d +1.5% | 1m +3.6% | 3m -8.4%
52-week range: 80.74 - 99.32 (now 48.4% of the way up)
Volatility: ATR(14) 1.35 (1.5% of price) | annualised 20d 22.5%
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
Three-year record: +15.1% a year | beta to the market 0.88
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 227.85M | fund size: 20.45B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Switzerland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f5eb8fd4fbd91e5f59f7d3f7af4&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-switzerland-etf-us4642867497&c=8741580649413279556&mkt=en-us)  
  <sub>Business Insider, 45h ago</sub>  
  Copyright © 2026 Insider Inc. All rights reserved. Registration on or use of this site constitutes acceptance of our Terms of Service and Privacy Policy.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.96 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 62.43 (+0.8%), 50d 63.29 (-0.5%), 200d 61.95 (+1.6%); 50d above 200d
Momentum: RSI(14) 54.0 | MACD -0.376 vs signal -0.482 (histogram 0.106)
Returns: 1d +0.6% | 5d +3.5% | 1m -0.9% | 3m +3.8%
52-week range: 56.31 - 66.56 (now 64.9% of the way up)
Volatility: ATR(14) 0.69 (1.1% of price) | annualised 20d 15.5%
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
Three-year record: +11.5% a year | beta to the market 0.79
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
Weighted price target: +2.6% above the current prices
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
Shares outstanding: 28.62M | fund size: 1.80B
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
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.63 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 60.75 (+1.4%), 50d 62.56 (-1.5%), 200d 65.04 (-5.2%); 50d below 200d
Momentum: RSI(14) 51.9 | MACD -0.395 vs signal -0.712 (histogram 0.317)
Returns: 1d +0.5% | 5d +1.4% | 1m +2.2% | 3m -9.4%
52-week range: 55.33 - 71.61 (now 38.7% of the way up)
Volatility: ATR(14) 0.91 (1.5% of price) | annualised 20d 19.3%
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
Three-year record: +14.4% a year | beta to the market 1.11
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
Weighted price target: +46.6% above the current prices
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
Shares outstanding: 5.55M | fund size: 342.05M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWN)

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Both European Indexes Rose 0.3%. The Two-Year Gap Is 55 Points.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f65009146769ce4b6f5b4d60c54&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fboth-european-indexes-rose-0-point-3-percent-the-two-year-gap-is-55-points-2612%2f&c=7373983674530546948&mkt=en-us)  
  <sub>ainvest, 8h ago</sub>  
  The CAC 40 and IBEX 35 both rose about 0.3% on Christmas Eve, but their two-year price-return gap hit 55 percentage points.
- [西班牙ETF-iShares MSCI收涨0.52%，成交额1061.48万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f65009146769ce4b6f5b4d60c54&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeqye1263451.shtml&c=15115199865601289937&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月24日，西班牙ETF-iShares MSCI（EWP）收涨0.52%，报55.71美元，成交额1061.48万美元，市值18.93亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.70 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 55.99 (-0.5%), 50d 57.12 (-2.5%), 200d 58.19 (-4.3%); 50d below 200d
Momentum: RSI(14) 46.9 | MACD -0.705 vs signal -0.782 (histogram 0.078)
Returns: 1d -0.0% | 5d +3.0% | 1m -1.5% | 3m -9.0%
52-week range: 51.63 - 63.23 (now 35.1% of the way up)
Volatility: ATR(14) 0.78 (1.4% of price) | annualised 20d 20.0%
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
Three-year record: +26.1% a year | beta to the market 0.80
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
Ratings by weight: buy 39.7% | hold 60.3% | sell 0.0% (mean 2.30 on a 1=strong buy to 5=strong sell scale)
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 37.35M | fund size: 2.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wall Street eyes Santa rally as Taiwan stocks lag behind South Korea, Japan and China](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f748e3548b0b77dd8048a2861ac&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fwall-street-eyes-santa-rally-as-taiwan-stocks-lag-behind-south-korea-japan-and-china%2far-AA2kfnkK&c=5847710162906034398&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 15h ago</sub>  
  U.S. benchmark indexes are poised to end the week higher ahead of the Christmas holidays.
- [iShares MSCI Taiwan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f748e3548b0b77dd8048a2861ac&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fewt&c=16102284783825079396&mkt=en-us)  
  <sub>Insider, 31h ago</sub>  
  Live iShares MSCI Taiwan ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Asian Stocks Mostly Higher on US-China Truce Extension; Taiwan Weighed Down by Semiconductor Export Curbs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f748e3548b0b77dd8048a2861ac&url=https%3a%2f%2ffinance.biggo.com%2fnews%2ffa63057c-44c7-47df-bd6d-2585cd7125c3&c=12707581620605062666&mkt=en-us)  
  <sub>finance.biggo, 22h ago</sub>  
  Asian major stock markets generally rose in the latter half of the week after the US and China agreed to extend their trade truce by six months, ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.64 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 83.12 (-9.0%), 50d 91.57 (-17.4%), 200d 96.32 (-21.5%); 50d below 200d
Momentum: RSI(14) 39.6 | MACD -4.620 vs signal -4.432 (histogram -0.189)
Returns: 1d +0.8% | 5d -5.8% | 1m -10.5% | 3m -34.1%
52-week range: 62.53 - 118.00 (now 23.6% of the way up)
Volatility: ATR(14) 4.00 (5.3% of price) | annualised 20d 73.1%
Volume: 0.10x the 20-day average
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
Three-year record: +26.8% a year | beta to the market 1.42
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
Weighted price target: +66.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 85.00M | fund size: 6.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWU - iShares MSCI United Kingdom ETF Dividend History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f5a66574f29941fd3fbdaa0ca7f&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fEWU%2fdividends%2fhistory&c=11919237627117809888&mkt=en-us)  
  <sub>Seeking Alpha, 55h ago</sub>  
  Scan the QR code to download the mobile app.
- [英国ETF-iShares MSCI收涨0.96%，成交额6695.03万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f5a66574f29941fd3fbdaa0ca7f&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeqye1251637.shtml&c=10646635491981710718&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月24日，英国ETF-iShares MSCI（EWU）收涨0.96%，报46.11美元，成交额6695.03万美元，市值38.13亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.35 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 46.37 (-0.0%), 50d 46.93 (-1.2%), 200d 46.96 (-1.3%); 50d below 200d
Momentum: RSI(14) 50.7 | MACD -0.373 vs signal -0.391 (histogram 0.018)
Returns: 1d +0.5% | 5d +3.5% | 1m +1.1% | 3m -2.0%
52-week range: 43.85 - 49.39 (now 45.2% of the way up)
Volatility: ATR(14) 0.58 (1.3% of price) | annualised 20d 19.1%
Volume: 0.05x the 20-day average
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
Three-year record: +15.5% a year | beta to the market 0.68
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.98 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 67.80M | fund size: 3.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Mexico ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f78fa22454eb3d6e3ceb7437bf3&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2feww&c=16494022228612693454&mkt=en-us)  
  <sub>Barron's, 22h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [iShares MSCI Mexico ETF (EWW)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f78fa22454eb3d6e3ceb7437bf3&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWW%2flatest-news%2f&c=11875460064645588513&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [墨西哥投资指数ETF-iShares MSCI收涨0.57%，成交额3357.59万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f78fa22454eb3d6e3ceb7437bf3&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeqye1269598.shtml&c=17248307164498427435&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月24日，墨西哥投资指数ETF-iShares MSCI（EWW）收涨0.57%，报71.05美元，成交额3357.59万美元，市值13.93亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.07 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 71.07 (-0.0%), 50d 73.55 (-3.4%), 200d 75.27 (-5.6%); 50d below 200d
Momentum: RSI(14) 48.0 | MACD -1.059 vs signal -1.263 (histogram 0.205)
Returns: 1d +0.0% | 5d +4.2% | 1m -1.1% | 3m -3.1%
52-week range: 67.05 - 81.23 (now 28.3% of the way up)
Volatility: ATR(14) 1.34 (1.9% of price) | annualised 20d 22.0%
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
Three-year record: +5.1% a year | beta to the market 0.86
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.17 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.7% above the current prices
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
Shares outstanding: 18.90M | fund size: 1.34B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWY: Here's A Way To Get Exposure To Korean AI](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f71bb664b68a95d1780325ebe82&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979969-ewy-heres-a-way-to-get-exposure-to-korean-ai&c=1171021395190590576&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  The iShares MSCI South Korea ETF gives investors an easy way to own SK hynix, and Samsung, which together make up 43% of the fund and lead the AI memory market.
- [Wall Street eyes Santa rally as Taiwan stocks lag behind South Korea, Japan and China](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f71bb664b68a95d1780325ebe82&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fwall-street-eyes-santa-rally-as-taiwan-stocks-lag-behind-south-korea-japan-and-china%2far-AA2kfnkK&c=5847710162906034398&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 15h ago</sub>  
  U.S. benchmark indexes are poised to end the week higher ahead of the Christmas holidays.
- [Foreign chip stocks top the rankings. The selling came from abroad](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f71bb664b68a95d1780325ebe82&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fforeign-chip-stocks-top-the-rankings-the-selling-came-from-abroad-2612%2f&c=4438578361309011777&mkt=en-us)  
  <sub>ainvest, 9h ago</sub>  
  The chart is the clearest picture of the gap between earnings and price. SK hynix's Seoul share peaked at 2,919,000 won on June 22, 2026 and closed 2026 at 1,177,000 won, still about 102% above its ...
- [iShares MSCI South Korea ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f71bb664b68a95d1780325ebe82&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fewy&c=790452059397338268&mkt=en-us)  
  <sub>Insider, 22h ago</sub>  
  Live iShares MSCI South Korea ETF price, chart, historical prices and fund holdings from Markets Insider.
- [SK's $706 Million Divorce Bill Is Personal. The Voting Power Is the Surprise.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f71bb664b68a95d1780325ebe82&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fsks-706-million-divorce-bill-is-personal-the-voting-power-is-the-surprise-2612%2f&c=13241221489778419172&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  SK Inc Chairman Chey Tae-won must pay 944 billion won ($706M) in cash after South Korea's Supreme Court finalized his divorce settlement.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 127.21 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 137.56 (-7.5%), 50d 142.46 (-10.7%), 200d 164.50 (-22.7%); 50d below 200d
Momentum: RSI(14) 42.3 | MACD -5.391 vs signal -4.570 (histogram -0.821)
Returns: 1d -0.1% | 5d -1.2% | 1m -2.7% | 3m -32.0%
52-week range: 94.60 - 219.20 (now 26.2% of the way up)
Volatility: ATR(14) 5.96 (4.7% of price) | annualised 20d 75.5%
Volume: 0.13x the 20-day average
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
Three-year record: +32.3% a year | beta to the market 2.70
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 75.60M | fund size: 9.62B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Ibovespa vira o jogo e encosta nos 167 mil pontos após Trabuco anunciar equipe econômica](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f752dea4739b0e47cceea1eea67&url=https%3a%2f%2fwww.msn.com%2fpt-br%2fdinheiro%2feconomia%2fibovespa-vira-o-jogo-e-encosta-nos-167-mil-pontos-ap%25C3%25B3s-trabuco-anunciar-equipe-econ%25C3%25B4mica%2far-AA2kbcQB&c=11389134831705563668&mkt=en-us)  
  <sub>Estadão on MSN, 25h ago</sub>  
  Principal índice da B3 encerrou o último pregão antes do Natal em alta de 0,63%, enquanto dólar e juros futuros recuaram, em dia marcado também pela divulgação da prévia da inflação ...
- [Equipe de Trabuco anima Ibovespa e dólar recua a R$ 5,64](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f752dea4739b0e47cceea1eea67&url=https%3a%2f%2fwww.spacemoney.com.br%2feconomia%2fmacroeconomia%2fequipe-economica-trabuco-ibovespa-dolar%2f&c=4988515013288664349&mkt=en-us)  
  <sub>SpaceMoney, 27h ago</sub>  
  Usamos cookies para melhorar sua experiência, medir a audiência e personalizar a publicidade. Ao continuar navegando, você concorda com isso. Saiba mais na Política de privacidade e nos Termos de uso.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.30 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 30.71 (-1.3%), 50d 32.74 (-7.5%), 200d 35.96 (-15.8%); 50d below 200d
Momentum: RSI(14) 45.5 | MACD -0.710 vs signal -0.891 (histogram 0.181)
Returns: 1d +0.2% | 5d +2.3% | 1m +3.4% | 3m -17.7%
52-week range: 28.54 - 43.54 (now 11.7% of the way up)
Volatility: ATR(14) 0.76 (2.5% of price) | annualised 20d 44.9%
Volume: 0.02x the 20-day average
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
Three-year record: +0.9% a year | beta to the market 0.76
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
Weighted price target: +31.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 200.55M | fund size: 6.08B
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
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.95 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 60.37 (+1.0%), 50d 62.35 (-2.2%), 200d 65.98 (-7.6%); 50d below 200d
Momentum: RSI(14) 50.6 | MACD -0.670 vs signal -0.844 (histogram 0.175)
Returns: 1d +1.7% | 5d +4.3% | 1m +3.2% | 3m -7.5%
52-week range: 56.26 - 81.60 (now 18.5% of the way up)
Volatility: ATR(14) 1.34 (2.2% of price) | annualised 20d 28.2%
Volume: 0.62x the 20-day average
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
Three-year record: +19.7% a year | beta to the market 1.15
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.97 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 7.90M | fund size: 481.51M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EZA)

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [China Rare Earth Curbs Open A Less Obvious Route Than GDX](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f539e5f428ea6fa37d66b10ad51&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2fchina-rare-earth-curbs-open-140827653.html&c=8970081273825423250&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Metals and mining funds can look interchangeable on a screener. Pick one just by its name and you might end up with a very different bet than you meant, more gold than industrial metals or more ...
- [Canada's Christmas Eve Rally Was Not a Gold Story](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f539e5f428ea6fa37d66b10ad51&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fcanadas-christmas-eve-rally-was-not-a-gold-story-2612%2f&c=6888176005014109176&mkt=en-us)  
  <sub>ainvest, 8h ago</sub>  
  Toronto's S&P/TSX Composite futures rose 0.21% on Christmas Eve, but the article argues its roughly 11% YTD gain was not a gold story.
- [Gold ticks higher despite stronger than expected PCE inflation reading](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f539e5f428ea6fa37d66b10ad51&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fgold-ticks-higher-despite-stronger-than-expected-pce-inflation-reading%2far-AA2kelTd&c=4370234343034870281&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 24h ago</sub>  
  Gold futures turned modestly higher after initially losing ground following U.S. inflation data for November that topped estimates, supporting expectations for further interest rate increases from the ...
- [VanEck Gold Miners ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f539e5f428ea6fa37d66b10ad51&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvaneck-gold-miners-etf-us92189f1066&c=3954378611205053520&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live VanEck Gold Miners ETF price, chart, historical prices and fund holdings from Markets Insider.
- [金矿指数ETF-Market Vectors 美交所收涨1.49%，成交额9.43亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f539e5f428ea6fa37d66b10ad51&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeqxv6344311.shtml&c=7900920939631220080&mkt=en-us)  
  <sub>新浪财经, 17h ago</sub>  
  12月24日，金矿指数ETF-Market Vectors 美交所（GDX）收涨1.49%，报77.18美元，成交额9.43亿美元，市值246.05亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 77.80 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 78.71 (-1.2%), 50d 80.19 (-3.0%), 200d 85.90 (-9.4%); 50d below 200d
Momentum: RSI(14) 48.2 | MACD -0.947 vs signal -0.983 (histogram 0.036)
Returns: 1d +0.8% | 5d +0.7% | 1m +9.0% | 3m -16.2%
52-week range: 68.40 - 115.84 (now 19.8% of the way up)
Volatility: ATR(14) 2.73 (3.5% of price) | annualised 20d 44.1%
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
Three-year record: +35.4% a year | beta to the market 0.94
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
Weighted price target: +20.2% above the current prices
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
Share count change: 1 week: -0.0% (-9.82M) over 7d | 1 month: -7.7% (-2.08B) over 30d | 3 months: +2.5% (616.93M) over 90d
Shares outstanding: 321.26M | fund size: 24.99B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares Expanded Tech-Software Sector ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f4073d04a3484b1185481209070&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-expanded-tech-software-sector-etf-us4642875151&c=7297180070538033476&mkt=en-us)  
  <sub>Insider, 28h ago</sub>  
  Live iShares Expanded Tech-Software Sector ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.98 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 100.50 (+4.5%), 50d 101.80 (+3.1%), 200d 96.34 (+9.0%); 50d above 200d
Momentum: RSI(14) 59.7 | MACD 0.865 vs signal -0.000 (histogram 0.865)
Returns: 1d +1.4% | 5d +3.7% | 1m +10.1% | 3m -1.0%
52-week range: 74.67 - 112.67 (now 79.8% of the way up)
Volatility: ATR(14) 2.77 (2.6% of price) | annualised 20d 30.9%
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
Three-year record: +8.3% a year | beta to the market 1.15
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
Weighted price target: +16.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 12.50M | fund size: 1.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [India's Gold Investment Growth Broadens the Demand Base for New Supply](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6f434744b19b6f0948452034b4&url=https%3a%2f%2fwww.cruxinvestor.com%2fposts%2findias-gold-investment-growth-broadens-the-demand-base-for-new-supply&c=4019057251650948208&mkt=en-us)  
  <sub>cruxinvestor, 23h ago</sub>  
  India's gold ETF inflows and rising digital purchases emphasize the importance of resource expansion and mine development milestones in 2027.
- [EPI: Q4 Resilience And 2027 Outlook](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6f434744b19b6f0948452034b4&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979972-epi-q4-resilience-and-2027-outlook&c=14972236136326181802&mkt=en-us)  
  <sub>Seeking Alpha, 30h ago</sub>  
  WisdomTree India Earnings Fund shows resilience amid emerging-market selling; Jefferies sees India's strengths supporting 2027 markets despite risks.
- [VanEck Digital India ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6f434744b19b6f0948452034b4&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvaneck-digital-india-etf-us92189h7897&c=6628107029043783573&mkt=en-us)  
  <sub>Business Insider, 9h ago</sub>  
  Latest quote: 36.76 +0.22 (+0.61%) No data available Try again later Snapshot Updated Dec 24, 2026 08:19:01 AM ET Historical Prices No data available Try again later ...
- [VanEck India Growth Leaders ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6f434744b19b6f0948452034b4&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fglin&c=6673481507309444894&mkt=en-us)  
  <sub>Barron's, 26h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [How Is Betashares India Quality ETF Positioned Across Domestic Industries? (ASX:IIND)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6f434744b19b6f0948452034b4&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2fhow-is-betashares-india-quality-etf-positioned-across-domestic-industries-asxiind&c=17343883996182813620&mkt=en-us)  
  <sub>kalkine, 30h ago</sub>  
  The latest listed announcement, dated 4 December 2026, concerns November units on issue disclosure and forms part of the fund’s ongoing disclosure obligations.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.92 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 52.83 (-1.7%), 50d 50.95 (+1.9%), 200d 49.18 (+5.6%); 50d above 200d
Momentum: RSI(14) 46.1 | MACD 0.301 vs signal 0.563 (histogram -0.262)
Returns: 1d -0.7% | 5d -2.1% | 1m -1.6% | 3m +8.5%
52-week range: 45.42 - 54.56 (now 71.1% of the way up)
Volatility: ATR(14) 0.51 (1.0% of price) | annualised 20d 11.6%
Volume: 0.06x the 20-day average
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
Three-year record: +2.9% a year | beta to the market 0.45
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
Weighted price target: +17.6% above the current prices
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
Share count change: 1 week: +1.6% (117.48M) over 7d | 1 month: +31.9% (1.83B) over 30d | 3 months: +4.2% (304.93M) over 90d
Shares outstanding: 145.88M | fund size: 7.57B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.44 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 72.80 (+3.6%), 50d 70.92 (+6.4%), 200d 74.82 (+0.8%); 50d below 200d
Momentum: RSI(14) 61.7 | MACD 1.046 vs signal 0.750 (histogram 0.296)
Returns: 1d +0.2% | 5d +5.5% | 1m +10.7% | 3m +5.9%
52-week range: 66.17 - 84.41 (now 50.8% of the way up)
Volatility: ATR(14) 1.45 (1.9% of price) | annualised 20d 24.2%
Volume: 0.02x the 20-day average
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
Three-year record: +21.8% a year | beta to the market 0.99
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
Share count change: 1 week: -4.3% (-531.61M) over 7d | 1 month: -14.8% (-2.06B) over 30d | 3 months: +146.9% (7.06B) over 90d
Shares outstanding: 157.25M | fund size: 11.86B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming ITA)

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.51 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 80.50 (+0.0%), 50d 81.27 (-0.9%), 200d 82.09 (-1.9%); 50d below 200d
Momentum: RSI(14) 51.0 | MACD -0.746 vs signal -0.830 (histogram 0.083)
Returns: 1d +0.5% | 5d +3.8% | 1m +0.0% | 3m +1.5%
52-week range: 72.18 - 90.01 (now 46.7% of the way up)
Volatility: ATR(14) 1.44 (1.8% of price) | annualised 20d 22.3%
Volume: 0.04x the 20-day average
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
Three-year record: +7.3% a year | beta to the market 1.13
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
Weighted price target: +23.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 36d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 2.80M | fund size: 225.43M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming IYT)

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the iShares US Regional Banks ETF (IAT)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3558a94d50a96b0f3870f4ef69&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fshould-you-invest-in-the-ishares-us-regional-banks-etf-iat%2far-AA2kgFpA&c=7717840965535580116&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  The iShares U.S. Regional Banks ETF (IAT) was launched on May 1, 2006, and is a passively managed exchange traded fund designed to offer broad exposure to the Financials - Regional Banks segment of ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.21 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 64.10 (-4.5%), 50d 68.59 (-10.8%), 200d 70.70 (-13.4%); 50d below 200d
Momentum: RSI(14) 27.6 | MACD -2.473 vs signal -2.403 (histogram -0.070)
Returns: 1d +0.3% | 5d -0.2% | 1m -12.3% | 3m -14.5%
52-week range: 60.24 - 77.93 (now 5.5% of the way up)
Volatility: ATR(14) 1.19 (1.9% of price) | annualised 20d 16.6%
Volume: 0.02x the 20-day average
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
Three-year record: +7.8% a year | beta to the market 0.90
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
Weighted price target: +33.7% above the current prices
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
Share count change: 1 week: -0.7% (-27.81M) over 7d | 1 month: +12.9% (463.53M) over 30d | 3 months: +17.5% (603.38M) over 90d
Shares outstanding: 66.20M | fund size: 4.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street steps up Saudi wealth push – report](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f7abc2e42ef9bd9070726262d9b&url=https%3a%2f%2ffinance.yahoo.com%2fnews%2fstate-street-steps-saudi-wealth-101143919.html&c=6732561398630112109&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  The company intends to broaden its ETF offering and expects to launch custody services in Saudi Arabia during the first quarter.
- [Oil Likely to Slip on Supply Gains Despite Hormuz Risks: ETFs in Focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f7abc2e42ef9bd9070726262d9b&url=https%3a%2f%2ffinance.yahoo.com%2fenergy%2farticles%2foil-likely-slip-supply-gains-153200634.html&c=7916582039244092614&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  Oil prices are likely to slip as rising Saudi exports ease supply concerns. Explore U.S. ETFs that could benefit from lower crude prices.
- [State Street Corporation (STT) Stock: Rises as $6 Trillion Asset Manager Targets Saudi Expansion](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f7abc2e42ef9bd9070726262d9b&url=https%3a%2f%2fblockonomi.com%2fstate-street-corporation-stt-stock-rises-as-6-trillion-asset-manager-targets-saudi-expansion%2f&c=1416080036951293351&mkt=en-us)  
  <sub>Blockonomi, 26h ago</sub>  
  TLDR State Street stock climbs 0.50% to $157.10 as Saudi expansion plans gain traction. State Street targets Saudi family offices, wealth managers and local endowments. The $6 trillion asset manager ...
- [State Street's Saudi Push Has to Clear the Custody Fee Bar](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f7abc2e42ef9bd9070726262d9b&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fstate-streets-saudi-push-has-to-clear-the-custody-fee-bar-2612%2f&c=4083676503142887208&mkt=en-us)  
  <sub>ainvest, 31h ago</sub>  
  State Street's reported Saudi expansion offers access to roughly $1 trillion PIF, but thin basis-point fees limit revenue impact.
- [Tadawul Shares Close Week Lower; Saudi's Trade Surplus Rises in October](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f7abc2e42ef9bd9070726262d9b&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2ftadawul-shares-close-week-lower-saudi-s-trade-surplus-rises-in-october-ce7959dbd88dfe27&c=6910226874931048165&mkt=en-us)  
  <sub>MarketScreener, 10h ago</sub>  
  The Tadawul All Share Index closed out the trading week 0.09% lower on Thursday as it evaluated one of the last major economic releases by Saudi Arabia in 2026. The kingdom's merchandise trade ...
- [SNB Capital Upgrades Arab National Bank to Overweight, Trims PT](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f7abc2e42ef9bd9070726262d9b&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fsnb-capital-upgrades-arab-national-bank-to-overweight-trims-pt-ce7959dbd88ffe26&c=3334687280358641523&mkt=en-us)  
  <sub>MarketScreener, 9h ago</sub>  
  Arab National Bank is a Saudi Arabia-based banking company. The Company provides a full range of banking services, including Shariah-compliant non-commission-based products. Its o ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.76 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 34.75 (-2.9%), 50d 34.89 (-3.2%), 200d 37.28 (-9.4%); 50d below 200d
Momentum: RSI(14) 34.4 | MACD -0.419 vs signal -0.314 (histogram -0.105)
Returns: 1d -0.1% | 5d -0.5% | 1m -3.0% | 3m -8.9%
52-week range: 33.48 - 40.63 (now 3.9% of the way up)
Volatility: ATR(14) 0.31 (0.9% of price) | annualised 20d 15.5%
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
Three-year record: -3.1% a year | beta to the market 0.11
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
Weighted price target: +19.0% above the current prices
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
Share count change: 1 week: -0.3% (-1.64M) over 7d | 1 month: +4.1% (21.62M) over 30d | 3 months: -4.2% (-24.22M) over 90d
Shares outstanding: 16.39M | fund size: 553.41M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wall Street eyes Santa rally as Taiwan stocks lag behind South Korea, Japan and China](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6d10c2400383be3bfcb707e8bc&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fwall-street-eyes-santa-rally-as-taiwan-stocks-lag-behind-south-korea-japan-and-china%2far-AA2kfnkK&c=5847710162906034398&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 15h ago</sub>  
  U.S. benchmark indexes are poised to end the week higher ahead of the Christmas holidays.
- [China simplifies cross-border trade forex settlement starting Feb. 1, 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6d10c2400383be3bfcb707e8bc&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fchina-simplifies-cross-border-trade-forex-settlement-starting-feb-1-2027%2far-AA2kfvSH&c=4354433331246670553&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 15h ago</sub>  
  China’s State Administration of Foreign Exchange announced measures on Wednesday to streamline cross-border trade foreign exchange settlements and current-account transactions, taking effect February ...
- [US and China Extend Trade Truce Six Months to July 10, 2027: What It Means for Markets](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6d10c2400383be3bfcb707e8bc&url=https%3a%2f%2feurasiabusinessnews.com%2f2026%2f12%2f24%2fus-and-china-extend-trade-truce-six-months-to-july-10-2027-what-it-means-for-markets%2f&c=2676627231140616429&mkt=en-us)  
  <sub>Eurasia Business News, 23h ago</sub>  
  The U.S. and China extend their trade truce to July 2027 as chip export controls, rare earth threats and market risks persist.
- [ETFs in the Spotlight as China's Corporate Profits Jump 26% in Q2](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6d10c2400383be3bfcb707e8bc&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fTGHI%2fpressreleases%2f4491527%2ftouchpoint-group-announces-mou-with-ethernity-to-integrate-their-nft-product-with-the-touchpoint-platform%2f&c=12151227222438590015&mkt=en-us)  
  <sub>The Globe and Mail, 16h ago</sub>  
  Detailed price information for Touchpoint Group Holdings Inc (TGHI) from The Globe and Mail including charting and trades.
- [iShares MSCI China ETF (MCHI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6d10c2400383be3bfcb707e8bc&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fMCHI%2fseasonality%2f&c=8850008774580383959&mkt=en-us)  
  <sub>Yahoo Finance, 50h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [AM Markets Need to Know: Goldman buys TMAP, China truce, and more](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6d10c2400383be3bfcb707e8bc&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686566-am-markets-need-to-know-goldman-buys-tmap-china-truce-and-more&c=13840692765331804163&mkt=en-us)  
  <sub>Seeking Alpha, 12h ago</sub>  
  Stock index futures traded higher on Thursday as investors welcomed an extension of the U.S.-China trade truce, while Treasury yields were mixed ahead of a series of economic reports.
- [China's '58.5 Billion Yuan Injection' Was a Drain. The Yuan Was the Return.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6d10c2400383be3bfcb707e8bc&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fchinas-58-point-5-billion-yuan-injection-was-a-drain-the-yuan-was-the-return-2612%2f&c=14153524735710144675&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  The article argues the PBOC's 58.5B yuan overnight reverse repo was a net drain, not an injection, as 117B yuan matured.
- [Asian Stocks Mostly Higher on US-China Truce Extension; Taiwan Weighed Down by Semiconductor Export Curbs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f6d10c2400383be3bfcb707e8bc&url=https%3a%2f%2ffinance.biggo.com%2fnews%2ffa63057c-44c7-47df-bd6d-2585cd7125c3&c=12707581620605062666&mkt=en-us)  
  <sub>finance.biggo, 22h ago</sub>  
  Asian major stock markets generally rose in the latter half of the week after the US and China agreed to extend their trade truce by six months, ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.63 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 47.01 (+1.3%), 50d 48.47 (-1.7%), 200d 53.32 (-10.7%); 50d below 200d
Momentum: RSI(14) 51.8 | MACD -0.437 vs signal -0.652 (histogram 0.215)
Returns: 1d +0.7% | 5d +3.0% | 1m +2.2% | 3m -9.5%
52-week range: 45.88 - 64.26 (now 9.5% of the way up)
Volatility: ATR(14) 0.61 (1.3% of price) | annualised 20d 18.9%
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
Three-year record: +8.4% a year | beta to the market 0.51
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
Weighted price target: +62.1% above the current prices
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
Share count change: 1 week: -2.2% (-125.23M) over 7d | 1 month: -3.5% (-197.36M) over 30d | 3 months: -0.8% (-42.03M) over 90d
Shares outstanding: 115.49M | fund size: 5.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Here's How Low The AI Trade Could Go](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3f37614dc1a7b90a043cab7319&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979980-heres-how-low-the-ai-trade-could-go&c=13088918552808646865&mkt=en-us)  
  <sub>Seeking Alpha, 30h ago</sub>  
  The bear case on VanEck Semiconductor ETF: export curbs threaten chip revenue. There are three possible support levels where SMH can bottom out.
- [Stock market today: Dow, S&P 500, Nasdaq futures rise on trade truce extension with China — BLIN, SPCX, CTRX in focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3f37614dc1a7b90a043cab7319&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fstock-market-today-dow-s-p-500-nasdaq-futures-rise-on-trade-truce-extension-with-china-blin-spcx-ctrx-in-focus%2far-AA2kguUj&c=15427702677579191995&mkt=en-us)  
  <sub>Benzinga on MSN, 12h ago</sub>  
  U.S. stock futures rose on Thursday, with the Dow Jones and S&P 500 rising after closing in the green on Wednesday. Chip stocks rebounded on Wednesday, with the VanEck Semiconductor ETF (NASDAQ:SMH) ...
- [Dow Jones Futures Rise: Stocks Rally On China Trade Truce; Anthropic, SpaceX, Nvidia Lead](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3f37614dc1a7b90a043cab7319&url=https%3a%2f%2fwww.investors.com%2fmarket-trend%2fstock-market-today%2fdow-jones-futures-us-china-trade-truce-anthropic-spacex-nvidia%2f&c=15575121879745706187&mkt=en-us)  
  <sub>Investor's Business Daily, 25h ago</sub>  
  Nvidia stock, which is a Dow Jones, S&P 500 and Nasdaq titan, rallied 4.4% to 140.81. U.S. crude oil prices fell 3.6% to $81.29 a barrel. The 10-year Treasury yield rose about 2 basis points to 5.03%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 452.29 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 442.68 (+2.2%), 50d 477.07 (-5.2%), 200d 529.34 (-14.6%); 50d below 200d
Momentum: RSI(14) 49.6 | MACD -5.956 vs signal -11.776 (histogram 5.820)
Returns: 1d +0.1% | 5d -3.4% | 1m +6.0% | 3m -25.4%
52-week range: 360.13 - 668.91 (now 29.8% of the way up)
Volatility: ATR(14) 21.80 (4.8% of price) | annualised 20d 61.4%
Volume: 0.04x the 20-day average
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
Three-year record: +37.3% a year | beta to the market 2.32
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
Weighted price target: +49.5% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 36d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 11.67M | fund size: 5.28B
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
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.70 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 28.56 (-3.0%), 50d 30.11 (-8.0%), 200d 36.98 (-25.1%); 50d below 200d
Momentum: RSI(14) 37.3 | MACD -0.842 vs signal -0.867 (histogram 0.024)
Returns: 1d +0.5% | 5d +0.2% | 1m -5.8% | 3m -23.8%
52-week range: 27.06 - 43.74 (now 3.9% of the way up)
Volatility: ATR(14) 0.50 (1.8% of price) | annualised 20d 28.0%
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
Three-year record: -2.4% a year | beta to the market 0.59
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
Weighted price target: +34.7% above the current prices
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
Shares outstanding: 15.65M | fund size: 433.58M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming TUR)

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The State Of REITs: December 2026 Edition](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f4f5b9e4a93b62dd785b2921c14&url=https%3a%2f%2fseekingalpha.com%2fmp%2f1336-portfolio-income-solutions%2farticles%2f6375477-the-state-of-reits-december-2026-edition&c=6222202419758426642&mkt=en-us)  
  <sub>Seeking Alpha, 29h ago</sub>  
  The REIT sector averaged a modestly negative total return in November (-0.62%) but managed to outperform the Dow Jones Industrial Average (-1.7%), S&P ...
- [10 Years Of Underperformance: Assessing If REITs Are Still Worth It](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f4f5b9e4a93b62dd785b2921c14&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979535-10-years-of-underperformance-assessing-if-reits-are-still-worth-it&c=3569139071354899986&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  The short answer is that the last 10 years were highly unusual for REITs, and the next 10 years are likely to be very different. REITs came into this decade with far more leverage. Their valuations ...
- [不动产信托指数ETF-Vanguard收涨0.91%，成交额2.97亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f4f5b9e4a93b62dd785b2921c14&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-24%2fdetail-inkfeksh1360228.d.html%3fvt%3d4&c=9549115219304299502&mkt=en-us)  
  <sub>新浪财经, 15h ago</sub>  
  12月24日，不动产信托指数ETF-Vanguard（VNQ）收涨0.91%，报96.93美元，成交额2.97亿美元，市值391.81亿美元。行情数据• 开盘价：96.43美元• 最高价：96.97美元• 最低价：96.22美元• 成交量：307.08万股• ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 97.17 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 95.68 (+1.6%), 50d 94.85 (+2.4%), 200d 95.13 (+2.1%); 50d below 200d
Momentum: RSI(14) 60.8 | MACD 0.418 vs signal 0.285 (histogram 0.133)
Returns: 1d +0.2% | 5d +1.3% | 1m +2.5% | 3m +6.8%
52-week range: 87.00 - 100.95 (now 72.9% of the way up)
Volatility: ATR(14) 1.21 (1.2% of price) | annualised 20d 11.6%
Volume: 0.02x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.2% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 98d
Shares outstanding: 370.18M | fund size: 35.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Biotech ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f39c4764f7b8541daf2d98500f6&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fspdr-sp-biotech-etf-us78464a8707&c=11712111735741111465&mkt=en-us)  
  <sub>Insider, 12h ago</sub>  
  Live State Street SPDR S&P Biotech ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 157.98 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 159.01 (-0.6%), 50d 154.47 (+2.3%), 200d 147.18 (+7.3%); 50d above 200d
Momentum: RSI(14) 52.3 | MACD 0.757 vs signal 1.098 (histogram -0.341)
Returns: 1d +0.5% | 5d -1.6% | 1m +0.7% | 3m +1.9%
52-week range: 118.78 - 169.55 (now 77.2% of the way up)
Volatility: ATR(14) 3.78 (2.4% of price) | annualised 20d 23.5%
Volume: 0.07x the 20-day average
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
Three-year record: +21.3% a year | beta to the market 0.87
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
Weighted price target: -3.3% above the current prices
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
Share count change: 1 week: -0.4% (-43.56M) over 7d | 1 month: -10.3% (-1.27B) over 30d | 3 months: -0.9% (-103.75M) over 90d
Shares outstanding: 69.81M | fund size: 11.03B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Homebuilders ETF (XHB)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f51c686424fb29f9353ad78b43c&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXHB%2flatest-news%2f&c=9719883029930218591&mkt=en-us)  
  <sub>Yahoo Finance, 25h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [New Home Sales Trending Down After Downward Revisions](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f51c686424fb29f9353ad78b43c&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980034-new-home-sales-trending-down-after-downward-revisions&c=14072225649796219334&mkt=en-us)  
  <sub>Seeking Alpha, 27h ago</sub>  
  New home sales in the U.S. were down in November 2026. Worse, downward revisions for previous months sales for August through October confirm U.S. homebuilders are facing a downward trend.
- [房屋建筑商指数ETF-SPDR收涨0.7%，成交额1.18亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f51c686424fb29f9353ad78b43c&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-24%2fdoc-inkfeqye1266743.shtml&c=3507814616034278661&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月24日，房屋建筑商指数ETF-SPDR（XHB）收涨0.7%，报95.48美元，成交额1.18亿美元，市值15.9亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 96.00 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 99.39 (-3.4%), 50d 99.90 (-3.9%), 200d 102.67 (-6.5%); 50d below 200d
Momentum: RSI(14) 41.7 | MACD -1.566 vs signal -1.059 (histogram -0.506)
Returns: 1d +0.5% | 5d -0.0% | 1m -5.2% | 3m -2.4%
52-week range: 92.84 - 121.36 (now 11.1% of the way up)
Volatility: ATR(14) 2.14 (2.2% of price) | annualised 20d 23.0%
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
Three-year record: +0.6% a year | beta to the market 1.24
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
Weighted price target: +8.0% above the current prices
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
Direction: money going out (1 month)
Share count change: 1 week: +1.1% (16.45M) over 7d | 1 month: -3.4% (-55.77M) over 30d | 3 months: +21.7% (279.37M) over 90d
Shares outstanding: 16.31M | fund size: 1.57B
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
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 49.57 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 50.27 (-1.4%), 50d 51.07 (-2.9%), 200d 51.01 (-2.8%); 50d above 200d
Momentum: RSI(14) 46.2 | MACD -0.630 vs signal -0.588 (histogram -0.042)
Returns: 1d +0.5% | 5d +2.3% | 1m -1.2% | 3m -0.5%
52-week range: 45.35 - 53.90 (now 49.4% of the way up)
Volatility: ATR(14) 0.86 (1.7% of price) | annualised 20d 22.2%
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
Three-year record: +6.6% a year | beta to the market 0.72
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 71.92M | fund size: 3.57B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming XLB)

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Meta ordered to halt smart glasses sales in Netherlands — Gene Munster sees little to no impact on Meta, Apple](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3d05184c2685997464c122bf44&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fmeta-ordered-to-halt-smart-glasses-sales-in-netherlands-gene-munster-sees-little-to-no-impact-on-meta-apple%2far-AA2kgXvn&c=8067913441602267927&mkt=en-us)  
  <sub>Stocktwits on MSN, 9h ago</sub>  
  Meta faces penalties of €100,000 per day for non-compliance starting January 18, capped at €10 million. ・Gene Munster expects ambient computing to become a central feature of consumer technology over ...
- [State Street Communication Services Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3d05184c2685997464c122bf44&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-communication-services-select-sector-spdr-etf-us81369y8527&c=14034705741925362224&mkt=en-us)  
  <sub>Business Insider, 17h ago</sub>  
  State Street Communication Services Select Sector SPDR ETF price chart Latest quote: 117.82 +1.20 (+1.03%) No data available Try again later Snapshot Updated Dec 24, 2026 09:41:01 AM ET Historical ...
- [State Street Communication Services Select Sector SPDR ETF (XLC)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3d05184c2685997464c122bf44&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLC%2fnews%2f&c=6150397223429274647&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [10 foreign communication services stocks to watch heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3d05184c2685997464c122bf44&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686574-10-foreign-communication-services-stocks-to-watch-heading-into-2027&c=4300513745986820095&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  Seeking Alpha ranks 10 foreign communication services stocks for 2027, with VEON at 4.65 and Swisscom at 4.61 on its Quant system.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 117.93 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 111.26 (+6.0%), 50d 107.83 (+9.4%), 200d 111.30 (+6.0%); 50d below 200d
Momentum: RSI(14) 69.4 | MACD 2.380 vs signal 1.564 (histogram 0.816)
Returns: 1d +1.1% | 5d +6.1% | 1m +12.9% | 3m +4.4%
52-week range: 99.90 - 120.08 (now 89.4% of the way up)
Volatility: ATR(14) 2.17 (1.8% of price) | annualised 20d 21.7%
Volume: 0.03x the 20-day average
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
Weighted price target: +17.9% above the current prices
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
Share count change: 1 week: -7.1% (-1.75B) over 7d | 1 month: -9.8% (-2.47B) over 30d | 3 months: -2.0% (-468.33M) over 90d
Shares outstanding: 193.62M | fund size: 22.83B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Energy Stocks Still Look Cheap Heading Into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f2ae6884e2980fa6e3865ff9395&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980148-energy-stocks-still-look-cheap-heading-into-2027&c=1337788522307790134&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  The bull case for XLE: it trades at 12.3x forward earnings, and dividends use 40% of holdings’ free cash flow; Brent may fall to $85 in 2027.
- [Crude oil prices today: What’s driving WTI and what investors should watch next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f2ae6884e2980fa6e3865ff9395&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fcrude-oil-prices-today-what-s-driving-wti-and-what-investors-should-watch-next%2far-AA2kh5jX&c=132949117021740433&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 8h ago</sub>  
  Quick ReadHormuz bottlenecks keep a risk premium in crude, pushing WTI to nearly $87 while USO surges 97% this year.ConocoPhillips, a pure producer, feels crude moves directly, and spot WTI sits near ...
- [Core inflation hits 3-year high as oil prices slide. What it means for energy ETFs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f2ae6884e2980fa6e3865ff9395&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fcore-inflation-hits-3-year-high-as-oil-prices-slide-what-it-means-for-energy-etfs%2far-AA2ke1wC&c=3806437673944916601&mkt=en-us)  
  <sub>Benzinga on MSN, 26h ago</sub>  
  Energy ETFs have delivered gains of more than 40% in 2026, but a sharp correction in oil prices and renewed inflation concerns could complicate the rally heading into 2027. With U.S. core inflation ...
- [미국 11월 근원 PCE, 유가 하락 속 3년 만에 최고치···에너지 ETF 전망은?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f2ae6884e2980fa6e3865ff9395&url=https%3a%2f%2fkr.benzinga.com%2fnews%2fusa%2feconomy%2f%25eb%25af%25b8%25ea%25b5%25ad-11%25ec%259b%2594-%25ea%25b7%25bc%25ec%259b%2590-pce-%25ec%259c%25a0%25ea%25b0%2580-%25ed%2595%2598%25eb%259d%25bd-%25ec%2586%258d-3%25eb%2585%2584-%25eb%25a7%258c%25ec%2597%2590-%25ec%25b5%259c%25ea%25b3%25a0%25ec%25b9%2598%25ec%2597%2590%25eb%2584%2588%2f&c=11253799673254022698&mkt=en-us)  
  <sub>kr.benzinga, 24h ago</sub>  
  에너지 ETF는 2026년에 40% 이상의 수익률을 기록했으나, 유가의 급격한 조정과 재부상한 인플레이션 우려로 인해 2027년을 앞두고 있는 상승세가 난항을 겪을 수 있다. 유가가 하락하는 와중에도 미국의 근원 개인소비지출(PCE) 물가지수가 3년 만에 최고치를 기록함에 따라, 에너지 셀렉트 섹터 SPDR 펀드(NYSE:XLE) 및 iShares 미국 석 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.95 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 61.08 (+1.4%), 50d 63.41 (-2.3%), 200d 60.40 (+2.6%); 50d above 200d
Momentum: RSI(14) 53.0 | MACD -0.616 vs signal -0.945 (histogram 0.329)
Returns: 1d +0.7% | 5d +5.6% | 1m +2.5% | 3m -0.1%
52-week range: 44.20 - 70.02 (now 68.7% of the way up)
Volatility: ATR(14) 1.24 (2.0% of price) | annualised 20d 26.9%
Volume: 0.05x the 20-day average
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
Three-year record: +16.6% a year | beta to the market -0.04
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
Weighted price target: +14.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 186.42M | fund size: 11.55B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.85 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 55.46 (+0.7%), 50d 56.23 (-0.7%), 200d 54.45 (+2.6%); 50d above 200d
Momentum: RSI(14) 52.6 | MACD -0.373 vs signal -0.503 (histogram 0.130)
Returns: 1d +0.6% | 5d +2.9% | 1m -0.5% | 3m +1.8%
52-week range: 47.81 - 59.20 (now 70.6% of the way up)
Volatility: ATR(14) 0.80 (1.4% of price) | annualised 20d 17.1%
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
Three-year record: +15.7% a year | beta to the market 0.57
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
Weighted price target: +8.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 883.44M | fund size: 49.34B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 7 headline(s), none naming XLF)

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the First Trust RBA American Industrial Renaissance ETF (AIRR)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f421560461b9d55383734450f62&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fshould-you-invest-in-the-first-trust-rba-american-industrial-renaissance-etf-airr%2far-AA2kgKIq&c=1322606358761900952&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  The First Trust RBA American Industrial Renaissance ETF (AIRR) was launched on March 10, 2014, and is a passively managed exchange traded fund designed to offer broad exposure to the Industrials - ...
- [10 overseas industrial stocks to watch as global markets head into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f421560461b9d55383734450f62&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2f10-overseas-industrial-stocks-to-watch-as-global-markets-head-into-2027%2far-AA2kcwTE&c=11745654423221256233&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 31h ago</sub>  
  As 2026 draws to a close, global industrial and transportation companies are navigating a shifting economic environment marked by changing trade patterns, supply-chain adjustments, fluctuating fuel ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 169.18 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 166.33 (+1.7%), 50d 166.37 (+1.7%), 200d 172.34 (-1.8%); 50d below 200d
Momentum: RSI(14) 56.5 | MACD 0.099 vs signal -0.479 (histogram 0.578)
Returns: 1d +0.4% | 5d +3.4% | 1m +4.7% | 3m -0.7%
52-week range: 155.12 - 186.51 (now 44.8% of the way up)
Volatility: ATR(14) 2.82 (1.7% of price) | annualised 20d 23.2%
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
Three-year record: +15.2% a year | beta to the market 0.97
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 136.63M | fund size: 23.11B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should You Invest in the State Street Technology Select Sector SPDR ETF (XLK)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3b107749d2a38f15965327a2c0&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2finvest-state-street-technology-select-102002610.html&c=14140464571439337843&mkt=en-us)  
  <sub>Yahoo Finance, 12h ago</sub>  
  Launched on December 16, 1998, the State Street Technology Select Sector SPDR ETF (XLK) is a passively managed exchange traded fund designed to provide a broad exposure to the Technology - Broad ...
- [Semiconductor and hardware companies dominate foreign technology stock rankings](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3b107749d2a38f15965327a2c0&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fsemiconductor-and-hardware-companies-dominate-foreign-technology-stock-rankings%2far-AA2kgPin&c=5362172830904218544&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 11h ago</sub>  
  As 2026 draws to a close, the global technology sector continues to be shaped by developments in artificial intelligence, semiconductor demand, data center expansion, and rising investment in digital ...
- [PLTR近三月大幅跑赢科技指数 分析师一致强烈推荐](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f3b107749d2a38f15965327a2c0&url=https%3a%2f%2fcfi.net.cn%2fp20261224000038.html&c=9630456041000259507&mkt=en-us)  
  <sub>中财网, 20h ago</sub>  
  CFi.CN讯：Palantir Technologies(PLTR)目前市值约4975亿美元，属于超大型科技公司。其软件平台专注于数据整合、分析和人工智能应用，帮助企业和政府提升决策效率。 股价从10月12日创下的52周高点212.94美元回调3.4%，但过去三个月仍上涨11.2%，大幅跑赢同期下跌16.1%的科技板块ETF(XLK)。今年以来PLTR累计涨幅15.8%，略胜XLK的14.4%。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 167.73 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 161.54 (+3.8%), 50d 169.07 (-0.8%), 200d 173.70 (-3.4%); 50d below 200d
Momentum: RSI(14) 54.1 | MACD -0.455 vs signal -2.324 (histogram 1.869)
Returns: 1d +0.6% | 5d +1.4% | 1m +6.8% | 3m -14.5%
52-week range: 127.50 - 202.00 (now 54.0% of the way up)
Volatility: ATR(14) 5.03 (3.0% of price) | annualised 20d 38.4%
Volume: 0.03x the 20-day average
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
Three-year record: +20.4% a year | beta to the market 1.64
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
Weighted price target: +30.3% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 36d | 3 months: +0.0% (0.00) over 98d
Shares outstanding: 272.06M | fund size: 45.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Consumer Staples Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f49ff04447e8bdbdc78c55f93a6&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-consumer-staples-select-sector-spdr-etf-us81369y3080&c=16616874451488262208&mkt=en-us)  
  <sub>Insider, 26h ago</sub>  
  Live State Street Consumer Staples Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [10 foreign consumer staples stocks with bullish Quant Ratings heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f49ff04447e8bdbdc78c55f93a6&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686343-10-foreign-consumer-staples-stocks-with-bullish-quant-ratings-heading-into-2027&c=9530191360837975279&mkt=en-us)  
  <sub>Seeking Alpha, 30h ago</sub>  
  Seeking Alpha's Quant Ratings rank 10 foreign consumer staples stocks for 2027; Ocado leads at 4.75, with eight Buy ratings and one Hold.
- [Disc Medicine Resubmits NDA for Bitopertin to FDA for EPP and XLP Treatment](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f49ff04447e8bdbdc78c55f93a6&url=https%3a%2f%2fwww.quiverquant.com%2fnews%2fDisc%2bMedicine%2bResubmits%2bNDA%2bfor%2bBitopertin%2bto%2bFDA%2bfor%2bEPP%2band%2bXLP%2bTreatment&c=5284015598017833117&mkt=en-us)  
  <sub>quiverquant, 25h ago</sub>  
  Disc Medicine, Inc., a clinical-stage biopharmaceutical company, announced the resubmission of its New Drug Application for bitopertin, an oral glycine transporter 1 inhibitor, aimed at treating ...
- [The Great Sector Rotation - Has The Switch Been Flipped?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f49ff04447e8bdbdc78c55f93a6&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980043-great-sector-rotation-has-switch-been-flipped&c=16608151710399633717&mkt=en-us)  
  <sub>Seeking Alpha, 25h ago</sub>  
  Tech sector aggregated is no longer overvalued and consumer staples & consumer discretionary have many more overvalued than undervalued companies. This runs counterintuitive to expectations.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 88.71 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 89.98 (-1.4%), 50d 89.87 (-1.3%), 200d 85.30 (+4.0%); 50d above 200d
Momentum: RSI(14) 46.1 | MACD -0.580 vs signal -0.304 (histogram -0.277)
Returns: 1d +0.4% | 5d +0.8% | 1m -3.5% | 3m +8.1%
52-week range: 76.62 - 92.68 (now 75.3% of the way up)
Volatility: ATR(14) 1.34 (1.5% of price) | annualised 20d 15.4%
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
Three-year record: +10.3% a year | beta to the market 0.35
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
Weighted price target: +8.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 210.17M | fund size: 18.64B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Utilities Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f4b48c2442aa3e133952c6b2183&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-utilities-select-sector-spdr-etf-us81369y8865&c=2952486274783004614&mkt=en-us)  
  <sub>Insider, 13h ago</sub>  
  Live State Street Utilities Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.43 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 43.27 (+0.4%), 50d 43.16 (+0.6%), 200d 44.00 (-1.3%); 50d below 200d
Momentum: RSI(14) 54.0 | MACD -0.069 vs signal -0.093 (histogram 0.023)
Returns: 1d +0.2% | 5d +1.7% | 1m +0.1% | 3m +9.9%
52-week range: 39.25 - 47.73 (now 49.3% of the way up)
Volatility: ATR(14) 0.57 (1.3% of price) | annualised 20d 16.2%
Volume: 0.03x the 20-day average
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
Weighted price target: +11.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 163.27M | fund size: 7.09B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Health Care Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f37061f41dea0d98baee9137471&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-health-care-select-sector-spdr-etf-us81369y2090&c=932635043513092811&mkt=en-us)  
  <sub>Insider, 18h ago</sub>  
  Live State Street Health Care Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [10 foreign healthcare stocks with bullish quant ratings heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f37061f41dea0d98baee9137471&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2f10-foreign-healthcare-stocks-with-bullish-quant-ratings-heading-into-2027%2far-AA2kg5Up&c=7163092559861135299&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 11h ago</sub>  
  As 2026 draws to a close, the global healthcare sector continues to attract attention amid developments in biotechnology, pharmaceutical innovation, medical technology, and rising demand for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 180.72 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 180.85 (-0.1%), 50d 182.01 (-0.7%), 200d 163.70 (+10.4%); 50d above 200d
Momentum: RSI(14) 50.8 | MACD -0.893 vs signal -0.796 (histogram -0.096)
Returns: 1d +0.5% | 5d +1.6% | 1m -2.2% | 3m +5.9%
52-week range: 142.84 - 189.66 (now 80.9% of the way up)
Volatility: ATR(14) 2.83 (1.6% of price) | annualised 20d 15.2%
Volume: 0.03x the 20-day average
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
Three-year record: +11.6% a year | beta to the market 0.39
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
Weighted price target: +15.0% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 36d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 197.42M | fund size: 35.68B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wynn Resorts stock: Is WYNN underperforming the consumer discretionary sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f47923e4c64bd8967ee874b0b6a&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fwynn-resorts-stock-is-wynn-underperforming-the-consumer-discretionary-sector%2far-AA2kgCef&c=14341185030127667108&mkt=en-us)  
  <sub>Barchart on MSN, 13h ago</sub>  
  Las Vegas, Nevada-based Wynn Resorts, Limited (WYNN) designs, develops, and operates integrated resorts. Valued at $8.2 billion by market cap, the company offers amenities such as guest rooms and ...
- [ETFs in Focus as Amazon Posts Solid Q1 Earnings, Beats on Revenues](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f47923e4c64bd8967ee874b0b6a&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fGXPD-A%2fpressreleases%2f1648675%2fetfs-in-focus-as-amazon-posts-solid-q1-earnings-beats-on-revenues%2f&c=13269907111159974903&mkt=en-us)  
  <sub>The Globe and Mail, 16h ago</sub>  
  Detailed price information for GX Purecap MSCI Consumer Discretionary ETF (GXPD-A) from The Globe and Mail including charting and trades.
- [10 foreign consumer discretionary stocks with Strong Buy Quant Ratings heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f47923e4c64bd8967ee874b0b6a&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686268-10-foreign-consumer-discretionary-stocks-with-strong-buy-quant-ratings-heading-into-2027&c=8491190143508691768&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Ten foreign consumer stocks rank highest on Seeking Alpha's Quant system heading into 2027, led by Honda at 4.90; eight earn Strong Buy ratings.
- [Sector Leaderboard: winners and losers heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f47923e4c64bd8967ee874b0b6a&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686283-sector-leaderboard-winners-and-losers-heading-into-2027&c=4613046695775877912&mkt=en-us)  
  <sub>Seeking Alpha, 30h ago</sub>  
  Energy led all 11 S&P 500 (SP500) sectors in 2026 with a +37.2% gain, while consumer discretionary finished last with a -1.9% decline.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 119.14 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 117.66 (+1.3%), 50d 117.22 (+1.6%), 200d 115.50 (+3.1%); 50d above 200d
Momentum: RSI(14) 56.7 | MACD 0.078 vs signal -0.172 (histogram 0.250)
Returns: 1d +0.6% | 5d +3.3% | 1m +1.2% | 3m +7.8%
52-week range: 105.66 - 124.52 (now 71.5% of the way up)
Volatility: ATR(14) 1.99 (1.7% of price) | annualised 20d 18.6%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.82 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.7% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 36d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 120.25M | fund size: 14.33B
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
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.73 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 10.80 (-0.7%), 50d 11.13 (-3.6%), 200d 10.51 (+2.1%); 50d above 200d
Momentum: RSI(14) 46.7 | MACD -0.095 vs signal -0.123 (histogram 0.028)
Returns: 1d -0.7% | 5d -0.7% | 1m +0.4% | 3m -4.3%
52-week range: 9.02 - 12.47 (now 49.4% of the way up)
Volatility: ATR(14) 0.17 (1.6% of price) | annualised 20d 20.7%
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
Cost of holding this fund instead of sugar itself: -8.6% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -4.3%, commodity +0.5%, gap -4.8% | 6 months: fund +11.5%, commodity +30.4%, gap -18.9% | 12 months: fund +9.3%, commodity +17.9%, gap -8.6%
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
Share count change: 1 week: -1.0% (-389.63K) over 7d | 1 month: -36.0% (-22.23M) over 30d | 3 months: -28.9% (-16.04M) over 90d
Shares outstanding: 3.68M | fund size: 39.50M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming CANE)

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [GrainCorp Reports Nearly 8 Million Tonnes of Grain Receivals](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f908c9045eb842aefc3f3676576&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fgraincorp-reports-nearly-8-million-tonnes-of-grain-receivals-ce7959dad081f421&c=10100424839047862869&mkt=en-us)  
  <sub>MarketScreener, 32h ago</sub>  
  GrainCorp reported 7.5 million tonnes of grain receivals at its up-country sites in Australia as of Thursday, including 494,400 tonnes since its last report, according to a same-day statement by ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 17.13 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 17.11 (+0.1%), 50d 17.28 (-0.9%), 200d 18.09 (-5.3%); 50d below 200d
Momentum: RSI(14) 50.1 | MACD -0.115 vs signal -0.153 (histogram 0.038)
Returns: 1d +0.4% | 5d +2.5% | 1m +0.8% | 3m -13.2%
52-week range: 16.47 - 20.29 (now 17.3% of the way up)
Volatility: ATR(14) 0.22 (1.3% of price) | annualised 20d 15.0%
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
Cost of holding this fund instead of corn itself: -4.4% a year -- a steady drag
Measured: 3 months: fund -13.2%, commodity -15.3%, gap +2.2% | 6 months: fund +1.6%, commodity +8.4%, gap -6.8% | 12 months: fund -4.5%, commodity -0.1%, gap -4.4%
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
Share count change: 1 week: -0.9% (-1.28M) over 7d | 1 month: +25.6% (27.78M) over 30d | 3 months: -3.7% (-5.19M) over 90d
Shares outstanding: 7.95M | fund size: 136.12M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Copper (CPER) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [ETFs to Benefit as AI Boom & Energy Transition Fuel Copper Demand](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f891f3c4795a60c6e13ec0aab10&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fetfs-to-benefit-as-ai-boom-energy-transition-fuel-copper-demand%2far-AA2kdAHs&c=6044152711698458604&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 31h ago</sub>  
  Copper has emerged as one of the most strategic commodities as the global economy accelerates its transition toward artificial intelligence (AI). The metal has recently been benefiting from ...
- [CopperCorp Resources Inc. (TSXV:CPER) Closes First Tranche of Private Placement Raising Over $568,000](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f891f3c4795a60c6e13ec0aab10&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fcoppercorp-resources-inc-tsxv-cper-213153080.html&c=10324978936303289345&mkt=en-us)  
  <sub>Yahoo Finance, 25h ago</sub>  
  CopperCorp Resources Inc. has successfully closed the first tranche of its non-brokered private placement, raising gross proceeds of $568,315.97. The company, also known as CopperCorp, announced the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.85 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 32.79 (+0.2%), 50d 35.61 (-7.8%), 200d 37.56 (-12.5%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -0.811 vs signal -1.043 (histogram 0.233)
Returns: 1d +0.7% | 5d +0.6% | 1m +1.1% | 3m -19.1%
52-week range: 31.47 - 41.43 (now 13.8% of the way up)
Volatility: ATR(14) 0.62 (1.9% of price) | annualised 20d 24.8%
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
Cost of holding this fund instead of copper itself: -4.7% a year -- a steady drag
Measured: 3 months: fund -19.1%, commodity -17.5%, gap -1.6% | 6 months: fund -12.0%, commodity -10.1%, gap -2.0% | 12 months: fund -3.8%, commodity +0.9%, gap -4.7%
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
Share count change: 1 week: -3.2% (-16.04M) over 7d | 1 month: -25.8% (-170.26M) over 30d | 3 months: -18.6% (-112.10M) over 90d
Shares outstanding: 14.89M | fund size: 489.22M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Canada's Christmas Eve Rally Was Not a Gold Story](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f85f99743a6afcdda71e78e6968&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fcanadas-christmas-eve-rally-was-not-a-gold-story-2612%2f&c=6888176005014109176&mkt=en-us)  
  <sub>ainvest, 8h ago</sub>  
  Toronto's S&P/TSX Composite futures rose 0.21% on Christmas Eve, but the article argues its roughly 11% YTD gain was not a gold story.
- [Robert Kiyosaki Told CNN in February 2009 to Look at ‘Buying Gold if You Have a Lot of Money.’ $100,000 in Gold the Next Day Grew to About $370,600](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f85f99743a6afcdda71e78e6968&url=https%3a%2f%2f247wallst.com%2fpersonal-finance%2f2026%2f12%2f23%2frobert-kiyosaki-told-cnn-in-february-2009-to-look-at-buying-gold-if-you-have-a-lot-of-money-100000-in-gold-the-next-day-grew-to-about-370600%2f&c=5768298069110635623&mkt=en-us)  
  <sub>24/7 Wall St., 23h ago</sub>  
  On Feb. 4, 2009, Robert Kiyosaki told CNN to look at buying gold. $100,000 in gold the next day was worth about $370,600 as of the Dec. 18, 2026 close.
- [Gold ticks higher despite stronger than expected PCE inflation reading](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f85f99743a6afcdda71e78e6968&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fgold-ticks-higher-despite-stronger-than-expected-pce-inflation-reading%2far-AA2kelTd&c=4370234343034870281&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 24h ago</sub>  
  Gold futures turned modestly higher after initially losing ground following U.S. inflation data for November that topped estimates, supporting expectations for further interest rate increases from the ...
- [Gold and Crypto Got 24/7 Trading Hours in 2026. Not 24/7 Bidders.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f85f99743a6afcdda71e78e6968&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fgold-and-crypto-got-24-7-trading-hours-in-2026-not-24-7-bidders-2612%2f&c=7243691438397398482&mkt=en-us)  
  <sub>ainvest, 11h ago</sub>  
  Exchanges expanded 24/7 trading for gold, crypto and U.S. equities in 2026, but liquidity remains concentrated in traditional hours.
- [Her Mother Bought 20 Gold Coins for About $14,250 as Stocks Crashed in 2008 and Hid Them in the Freezer. Her 67-Year-Old Daughter Found Them Worth About $73,000, and the Gain ...](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f85f99743a6afcdda71e78e6968&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2fher-mother-bought-20-gold-042600090.html&c=17192669695803599257&mkt=en-us)  
  <sub>Yahoo Finance, 18h ago</sub>  
  A 67-year-old found 20 American Gold Eagles her late mother bought in October 2008 and kept wrapped in foil in the freezer. As of the Dec. 18, 2026 close, they were worth about $73,153.
- [[ETF 특징주] '금보다 국채' GLD 33% 떨어지고 SGOV 3.7% 상승](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f85f99743a6afcdda71e78e6968&url=https%3a%2f%2fwww.newspim.com%2fnews%2fview%2f20261224000964&c=29142061788612730&mkt=en-us)  
  <sub>뉴스핌, 12h ago</sub>  
  [서울=뉴스핌] 황숙혜 기자 = 대표적인 안전자산으로 꼽히는 금 상장지수펀드(ETF)가 올해 1월 고점 대비 33% 넘게 급락한 반면 미국 초단기 국채(T-Bills) ETF는 꾸준한 플러스 수익률을 기록하며 '진짜 안전자산'의 면모를 입증했다.23일(현지시간 ...
- [금 ETF GLD, 보유량 0.855톤 감소](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f85f99743a6afcdda71e78e6968&url=https%3a%2f%2fwww.tokenpost.kr%2fnews%2feconomy%2f459879&c=9313521374266150698&mkt=en-us)  
  <sub>토큰포스트, 14h ago</sub>  
  에스피디알 골드 트러스트의 금 보유량은 1036.926톤으로 집계됐다. 세계금협회가 집계한 11월 전 세계 금 ETF 흐름과는 기간과 대상이 다르다. 정밀 저울 한쪽에 놓인 금괴와 빈 계량 접시 / TokenPost.ai 에스피디알 골드 트러스트(SPDR Gold Trust·GLD)의 금 보유량이 전일보다 0.855톤 줄어 1036.926톤으로 집계됐다.
- [【凌雲趨勢】美股黃金ETF GLD兩日跌1.29% 持金量守住，為何反彈還要看美債？](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f85f99743a6afcdda71e78e6968&url=https%3a%2f%2fwww.bigmedia.com.tw%2farticle%2f1798077872137&c=17590086472374828729&mkt=en-us)  
  <sub>bigmedia, 13h ago</sub>  
  （鉅聞天下編輯部／綜合報導）美國11月核心物價月增0.2%，但公布數據當天，美國10年期實質公債殖利率與前一日同為2.86%。美股黃金ETF「SPDR黃金信託」（GLD）截至12月22日已連跌兩個交易日，第二天下跌時基金持金量並未再減。這組資料指向一個短線判斷：從平安夜縮短交易到12月29日，GLD ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 332.76 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 337.64 (-1.4%), 50d 351.67 (-5.4%), 200d 390.58 (-14.8%); 50d below 200d
Momentum: RSI(14) 42.8 | MACD -5.142 vs signal -5.353 (histogram 0.211)
Returns: 1d +0.4% | 5d -1.9% | 1m +2.2% | 3m -15.4%
52-week range: 322.87 - 495.90 (now 5.7% of the way up)
Volatility: ATR(14) 6.40 (1.9% of price) | annualised 20d 25.0%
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
Cost of holding this fund instead of gold itself: -0.5% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -15.4%, commodity -15.6%, gap +0.2% | 6 months: fund -10.9%, commodity -11.0%, gap +0.0% | 12 months: fund -19.6%, commodity -19.1%, gap -0.5%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 260.30M | fund size: 86.62B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Bought Silver at January’s Peak? The SLV ETF Is Down 65% Since](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f872b6b4269a4036aecad99139e&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2fbought-silver-january-peak-slv-215752303.html&c=4826612539701349015&mkt=en-us)  
  <sub>Yahoo Finance, 25h ago</sub>  
  One Friday in January erased more than a quarter of SLV's value in a single session, and the Fed is still tightening. Even the most optimistic bank forecast for silver leaves January's buyers far from ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.29 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 39.36 (-2.7%), 50d 43.21 (-11.4%), 200d 56.87 (-32.7%); 50d below 200d
Momentum: RSI(14) 41.9 | MACD -1.459 vs signal -1.622 (histogram 0.164)
Returns: 1d +1.1% | 5d -2.5% | 1m +3.9% | 3m -34.1%
52-week range: 36.84 - 105.60 (now 2.1% of the way up)
Volatility: ATR(14) 1.40 (3.7% of price) | annualised 20d 49.1%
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
Cost of holding this fund instead of silver itself: -1.3% a year -- a steady drag
Measured: 3 months: fund -34.1%, commodity -33.8%, gap -0.4% | 6 months: fund -28.1%, commodity -28.2%, gap +0.0% | 12 months: fund -40.9%, commodity -39.6%, gap -1.3%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 341.45M | fund size: 13.07B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Soybean futures rise as outlook for South American weather turns adverse for crops](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f9c58334d0ab6a9167aad566ad2&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fsoybean-futures-rise-as-outlook-for-south-american-weather-turns-adverse-for-crops%2far-AA2kegSF&c=2010064326402976965&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 23h ago</sub>  
  U.S. soybean futures on Wednesday recouped some of the previous session's large losses, rising on forecasts for hot and dry weather in Brazil and other South American growing areas that could boost ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.96 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 26.42 (+2.1%), 50d 26.21 (+2.9%), 200d 25.66 (+5.1%); 50d above 200d
Momentum: RSI(14) 59.2 | MACD 0.151 vs signal 0.075 (histogram 0.076)
Returns: 1d +1.5% | 5d +4.0% | 1m +4.7% | 3m -3.4%
52-week range: 21.71 - 28.14 (now 81.6% of the way up)
Volatility: ATR(14) 0.33 (1.2% of price) | annualised 20d 17.9%
Volume: 0.45x the 20-day average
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
Measured: 3 months: fund -3.4%, commodity -2.8%, gap -0.6% | 6 months: fund +9.8%, commodity +13.8%, gap -4.1% | 12 months: fund +21.8%, commodity +21.9%, gap -0.2%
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
Share count change: 1 week: -2.5% (-992.39K) over 7d | 1 month: -7.5% (-3.08M) over 30d | 3 months: -14.3% (-6.37M) over 90d
Shares outstanding: 1.41M | fund size: 38.15M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [United States Natural Gas Fund, LP (UNG)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f8e651e4e5a85c3ff4e0c47d8c9&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fUNG%2fseasonality%2f&c=14656683815309697402&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [Natural Gas in 15 Minutes Is a Coin Toss With a Spread, a Fee and a Reset](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f8e651e4e5a85c3ff4e0c47d8c9&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fnatural-gas-in-15-minutes-is-a-coin-toss-with-a-spread-a-fee-and-a-reset-2612%2f&c=9918236096242525230&mkt=en-us)  
  <sub>ainvest, 31h ago</sub>  
  The article argues 15-minute natural gas moves are driven by order flow, positioning and surprises, not public data alone.
- [Natural Gas Futures Price Forecast — NGF27 ($3.51) $3.74 Upside Target on 101 Bcf Draw vs 227 Bcf Surplus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f8e651e4e5a85c3ff4e0c47d8c9&url=https%3a%2f%2fwww.europesays.com%2f3463801%2f&c=4647164855070676544&mkt=en-us)  
  <sub>europesays, 25h ago</sub>  
  January natural gas futures traded at $3.510 per million British thermal units at 12:26 p.m. ET on Wednesday, down 6.9 cents or 1.93%. The contract opened at ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 9.95 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 10.31 (-3.5%), 50d 10.09 (-1.4%), 200d 10.72 (-7.2%); 50d below 200d
Momentum: RSI(14) 44.8 | MACD 0.038 vs signal 0.106 (histogram -0.068)
Returns: 1d -3.9% | 5d -3.2% | 1m -3.6% | 3m -10.6%
52-week range: 9.00 - 16.90 (now 12.0% of the way up)
Volatility: ATR(14) 0.41 (4.1% of price) | annualised 20d 56.1%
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
Cost of holding this fund instead of natural gas itself: 7.4% a year -- the roll has been paying this fund
Measured: 3 months: fund -10.6%, commodity -3.8%, gap -6.8% | 6 months: fund -16.2%, commodity -4.8%, gap -11.4% | 12 months: fund -22.9%, commodity -30.2%, gap +7.4%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 12.08M | fund size: 120.23M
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
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 136.17 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 136.71 (-0.4%), 50d 145.55 (-6.4%), 200d 135.02 (+0.9%); 50d above 200d
Momentum: RSI(14) 47.0 | MACD -1.705 vs signal -2.674 (histogram 0.969)
Returns: 1d -0.9% | 5d +0.1% | 1m +0.5% | 3m -8.2%
52-week range: 67.79 - 169.53 (now 67.2% of the way up)
Volatility: ATR(14) 4.15 (3.0% of price) | annualised 20d 41.1%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 34d | 3 months: +0.0% (0.00) over 97d
Shares outstanding: 119.10M | fund size: 16.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming USO)

### Wheat (WEAT) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Teucrium 2x Daily Wheat ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f9733844d9f9d98c8a449504c1c&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fteucrium-2x-daily-wheat-etf-us53656g2820&c=2204406895958917261&mkt=en-us)  
  <sub>Business Insider, 54h ago</sub>  
  Latest quote: 12.93-0.47 (-3.51%) No data available Try again later Snapshot Updated Dec 22, 2026 12:03:01 PM ET Historical Prices No data available Try again later ...
- [GrainCorp Reports Nearly 8 Million Tonnes of Grain Receivals](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2d2f9733844d9f9d98c8a449504c1c&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fgraincorp-reports-nearly-8-million-tonnes-of-grain-receivals-ce7959dad081f421&c=10100424839047862869&mkt=en-us)  
  <sub>MarketScreener, 32h ago</sub>  
  GrainCorp reported 7.5 million tonnes of grain receivals at its up-country sites in Australia as of Thursday, including 494,400 tonnes since its last report, according to a same-day statement by ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.05 on the week) | 5-year 4.86% (+0.05 on the week) | 10-year 5.02% (+0.05 on the week) | 30-year 5.42% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.10 (+0.04 on the week)
Volatility (VIX): 15.40 (-5.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.22 (bar of 2026-12-24), from 502 daily bars
Trend: vs 20d SMA 20.71 (-2.3%), 50d 21.61 (-6.4%), 200d 23.51 (-14.0%); 50d below 200d
Momentum: RSI(14) 36.7 | MACD -0.470 vs signal -0.504 (histogram 0.033)
Returns: 1d -0.4% | 5d +0.9% | 1m -5.3% | 3m -20.7%
52-week range: 19.88 - 28.00 (now 4.2% of the way up)
Volatility: ATR(14) 0.34 (1.7% of price) | annualised 20d 16.3%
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
Cost of holding this fund instead of wheat itself: -6.8% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -20.7%, commodity -21.7%, gap +1.0% | 6 months: fund -8.8%, commodity -4.8%, gap -4.0% | 12 months: fund -0.2%, commodity +6.5%, gap -6.8%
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
Share count change: 1 week: +1.7% (3.52M) over 7d | 1 month: -4.0% (-8.78M) over 30d | 3 months: -24.6% (-69.41M) over 90d
Shares outstanding: 10.51M | fund size: 212.56M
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

