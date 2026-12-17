# Daily report

**17 Dec 2026, 16:44 Israel time (14:44 UTC)** · 80 names checked · 0 traded · 70 with a problem

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 0 | 6 | 10 |
| Whole-market funds | 14 | 0 | 0 | 14 |
| Sector and country funds | 41 | 0 | 3 | 38 |
| Commodities | 9 | 0 | 1 | 8 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| ASML (ASML) · Company | **Stop raised.** At +0.53R, following the price. Stop-loss raised 1223.31 → 1266.42. |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +2.07R, following the price. Stop-loss raised 774.80 → 779.39. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.38R, holding 74 shares. Stop-loss 66.93. |
| HDFC Bank (HDB) · Company | **Holding.** +4.86R, holding 51 shares. Stop-loss 27.66. |
| India (INDA) · Sector or country | **Holding.** -0.00R, holding 2 shares. Stop-loss 53.73. |
| Microsoft (MSFT) · Company | **Holding.** +1.16R, holding 7 shares. Stop-loss 451.52. |
| Nvidia (NVDA) · Company | **Holding.** -0.10R, holding 1 shares. Stop-loss 141.22. |
| Royal Bank of Canada (RY) · Company | **Holding.** +1.37R, holding 1 shares. Stop-loss 184.05. |
| Oil (USO) · Commodity | **Holding.** +0.26R, holding 19 shares. Stop-loss 137.00. |
| US media and communication (XLC) · Sector or country | **Holding.** +1.12R, holding 44 shares. Stop-loss 106.95. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML Shed 30% of Its Value Over Half a Year: These professional Analysts Expect It to Double Quickly](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47ade354ceb81d9a1ba3be86dd1&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fasml-shed-30-of-its-value-over-half-a-year-these-professional-analysts-expect-it-to-double-quickly%2far-AA2jMod8&c=4668538896031451366&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 10h ago</sub>  
  Quick ReadASML (NASDAQ:ASML) sank 26% in six months despite record results, leaving analysts' $1,977 consensus target implying roughly 49% upside.Management says customer demand will outpace supply ...
- [Why ASML Holding stock popped today](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47ade354ceb81d9a1ba3be86dd1&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fwhy-asml-holding-stock-popped-today%2far-AA2jGT8p&c=5010748551855996126&mkt=en-us)  
  <sub>The Motley Fool on MSN, 31h ago</sub>  
  Bank of America cut its price target on ASML -- then told you to buy it anyway.
- [ASML broke ground on new flow factory as stock rises 5%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47ade354ceb81d9a1ba3be86dd1&url=https%3a%2f%2ftradersunion.com%2fnews%2fcompanies%2fshow%2f4746313-asml-stock-rises-5percent-to%2f&c=11807289772205400320&mkt=en-us)  
  <sub>tradersunion, 13h ago</sub>  
  ASML stock is up 5% today at €1,288. The company broke ground on a new DUV lithography flow factory at its BIC North campus.
- [BAE Invests in ASML-Linked Startup Developing Secure Chips](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47ade354ceb81d9a1ba3be86dd1&url=https%3a%2f%2fwww.bloomberg.com%2fnews%2farticles%2f2026-12-17%2fbae-invests-in-asml-linked-startup-developing-secure-chips&c=13653132053986315958&mkt=en-us)  
  <sub>Bloomberg, 15h ago</sub>  
  BAE Systems Plc is partnering with Dutch startup Fortaegis Technologies to trial secure semiconductors in several of the British company’s defense platforms.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,384.89 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 1,320.66 (+4.9%), 50d 1,473.74 (-6.0%), 200d 1,590.80 (-12.9%); 50d below 200d
Momentum: RSI(14) 51.5 | MACD -41.963 vs signal -56.269 (histogram 14.307)
Returns: 1d +4.2% | 5d +11.1% | 1m +0.1% | 3m -17.6%
52-week range: 1,015.43 - 1,989.44 (now 37.9% of the way up)
Volatility: ATR(14) 59.47 (4.3% of price) | annualised 20d 62.5%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 533.76B
Valuation: trailing P/E 34.18 | forward P/E 21.63 | P/B 1,189.13 | PEG n/a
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
Price target: mean 1,973.55 (+42.5% vs last close), range 828.13 - 2,813.71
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

- [Caterpillar stock rises as Barclays upgrades shares, cuts price target to $625](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f482bfc344ed86fd18fe0dfe089d&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fcaterpillar-stock-rises-as-barclays-upgrades-shares-cuts-price-target-to-625%2far-AA2jHvpZ&c=5777422470055793432&mkt=en-us)  
  <sub>Invezz on MSN, 31h ago</sub>  
  Caterpillar (CAT) shares rose on Wednesday after Barclays upgraded the industrial machinery manufacturer, citing improving fundamentals, replacement demand and opportunities linked to infrastructure ...
- [Is CAT Stock's Drop A Bargain Or A Warning?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f482bfc344ed86fd18fe0dfe089d&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fcat-stocks-drop-bargain-warning-150752007.html&c=4954754143446172638&mkt=en-us)  
  <sub>Yahoo Finance, 32h ago</sub>  
  Caterpillar (CAT) stock has lost about half its value since the end of June, and the past month has taken it down further. If you've been waiting for a better price, that's hard to ignore. Buying ...
- [CAT stock gets Barclays upgrade: Analyst says 'lagging' ISM, price cost relief will carry 2027 earnings](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f482bfc344ed86fd18fe0dfe089d&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fcat-stock-gets-barclays-upgrade-analyst-says-lagging-ism-price-cost-relief-will-carry-2027-earnings%2far-AA2jIQ8Y&c=17315427118702275500&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 23h ago</sub>  
  Barclays upgraded Caterpillar to ‘Overweight’ from ‘Equal Weight,’ while lowering its price target to $625 from $900, according to TheFly.
- [Call of the Day: Barclays says buy CAT](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f482bfc344ed86fd18fe0dfe089d&url=https%3a%2f%2fwww.cnbc.com%2fvideo%2f2026%2f12%2f16%2fcall-of-the-day-barclays-says-buy-cat.html&c=7086452169659168636&mkt=en-us)  
  <sub>CNBC, 23h ago</sub>  
  The 'Fast Money' traders discuss Barclays buy call on Caterpillar. Got a confidential news tip? We want to hear from you. Sign up for free newsletters and get more CNBC delivered to your inbox Get ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 560.82 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 555.01 (+1.0%), 50d 621.75 (-9.8%), 200d 786.58 (-28.7%); 50d below 200d
Momentum: RSI(14) 46.2 | MACD -20.244 vs signal -23.662 (histogram 3.418)
Returns: 1d +3.0% | 5d +5.8% | 1m -1.7% | 3m -30.7%
52-week range: 510.45 - 1,064.90 (now 9.1% of the way up)
Volatility: ATR(14) 23.35 (4.2% of price) | annualised 20d 54.2%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 256.63B
Valuation: trailing P/E 22.01 | forward P/E 17.45 | P/B 11.95 | PEG n/a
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
Ratings: 3 strong buy, 15 buy, 10 hold, 1 sell, 0 strong sell
Price target: mean 778.18 (+38.8% vs last close), range 575.00 - 1,013.00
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

- [Elbit Systems' Surface-to-Surface Missiles Selected for the German Armed Forces Modernization Program](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4837c0340e7bbd74a7d6a0c07fa&url=https%3a%2f%2fwww.stocktitan.net%2fnews%2fESLT%2felbit-systems-surface-to-surface-missiles-selected-for-the-german-ovo3lnyn3ce6.html&c=5150768587365598543&mkt=en-us)  
  <sub>Stock Titan, 16h ago</sub>  
  Bundestag committees approved funding for rockets, missiles and a German production line. Deals still need government approvals and contractual steps.
- [3 things investors should know about Elbit's Q3](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4837c0340e7bbd74a7d6a0c07fa&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2f3-things-investors-should-know-about-elbit-s-q3%2far-AA2jLNS4&c=8786157485012382795&mkt=en-us)  
  <sub>The Motley Fool on MSN, 12h ago</sub>  
  Elbit's record $33 billion backlog lets management pick more profitable orders, while some customers are now paying for new facilities.
- [Elbit Systems stock: METLEN signs Greek PULS framework deal](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4837c0340e7bbd74a7d6a0c07fa&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2felbit-systems-stock-metlen-signs-greek-puls-framework-deal%2f70679029&c=3014036396857575631&mkt=en-us)  
  <sub>Ad Hoc News, 29h ago</sub>  
  Elbit Systems stock is in focus after METLEN and Elbit Systems signed a Framework Cooperation Contract on Wednesday, December 16, for Greece's PULS program. The agreement brings METLEN's M ...
- [Elbit Systems Ltd](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4837c0340e7bbd74a7d6a0c07fa&url=https%3a%2f%2f247wallst.com%2fcompanies%2feslt%2fprice-prediction%2f&c=13985047916096011344&mkt=en-us)  
  <sub>24/7 Wall St, 20h ago</sub>  
  Looking ahead to 2030, our model projects ESLT could trade at an average price of $1,159.18, with a potential range between $869.39 and $1,448.98. This represents a potential 41.2% return from today’s ...
- [A Stray Shell Killed Four Peacekeepers. The Defense Business Is Somewhere Else.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4837c0340e7bbd74a7d6a0c07fa&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fa-stray-shell-killed-four-peacekeepers-the-defense-business-is-somewhere-else-2612%2f&c=11854091602488406547&mkt=en-us)  
  <sub>ainvest, 12h ago</sub>  
  Elbit Systems' roughly €7 billion German rocket package, part of nearly €21 billion in German procurement, is the material defense deal, not the stray ...
- [Israel's Elbit set for record German rocket order worth up to €7bn](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4837c0340e7bbd74a7d6a0c07fa&url=https%3a%2f%2ffinance.yahoo.com%2feconomy%2fpolicy%2farticles%2fisraels-elbit-set-record-german-105127605.html&c=18285105963749194733&mkt=en-us)  
  <sub>Yahoo Finance, 12h ago</sub>  
  A German parliamentary committee approved Elbit Systems' Extra rocket package on December 16. The order is valued at €6.
- [Elbit Systems Awarded Contracts Totaling Approximately $5 Billion to Supply Surface-to-Surface Missiles to the German Armed Forces and Establish a Missile Production Line in ...](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4837c0340e7bbd74a7d6a0c07fa&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2farticles%2felbit-systems-awarded-contracts-totaling-133700867.html&c=14993485963200636582&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Elbit Systems Ltd. (NASDAQ: ESLT) (TASE: ESLT) ("Elbit Systems" or the "Company") announced today that it has been awarded contracts totaling approximately $4.915 billion (approximately €4.490 billion ...
- [Germany approves funding for Elbit Systems missiles](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4837c0340e7bbd74a7d6a0c07fa&url=https%3a%2f%2fgrafa.com%2fen%2fnews%2funited-states%2felbit-systems-germany-rocket-missile-procurement-approval&c=7784199759549596222&mkt=en-us)  
  <sub>Grafa, 15h ago</sub>  
  Elbit Systems (NASDAQ:ESLT) announces German parliamentary funding approval for rocket and missile purchases and local missile production.
- [Elbit Systems Wins Contracts Valued at $4.92 Billion to Supply Missiles to Germany, Establish Production Line](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4837c0340e7bbd74a7d6a0c07fa&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2felbit-systems-wins-contracts-valued-at-4-92-billion-to-supply-missiles-to-germany-establish-produc-ce7850dddb8bf521&c=16800783431438092522&mkt=en-us)  
  <sub>MarketScreener, 8h ago</sub>  
  Israel's Elbit Systems gets $4.9 billion German surface to surface missile deals RE 08:26am Elbit Systems receives $4.9 billion in surface-to-surface missile contracts from the German armed forces ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 826.69 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 732.31 (+12.9%), 50d 727.99 (+13.6%), 200d 785.54 (+5.2%); 50d below 200d
Momentum: RSI(14) 70.8 | MACD 27.796 vs signal 14.815 (histogram 12.980)
Returns: 1d +0.7% | 5d +8.5% | 1m +14.7% | 3m +11.2%
52-week range: 538.98 - 1,014.33 (now 60.5% of the way up)
Volatility: ATR(14) 23.17 (2.8% of price) | annualised 20d 31.6%
Volume: 0.14x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 38.76B
Valuation: trailing P/E 56.74 | forward P/E 40.58 | P/B 8.48 | PEG n/a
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
Price target: mean 854.83 (+3.4% vs last close), range 739.00 - 945.00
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

- [Alphabet (GOOGL) Stock Edges Up After Hours as Google Launches Titanium Cyber Model](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47b8dec4b128fb025cf3ccc8f63&url=https%3a%2f%2fcoincentral.com%2falphabet-googl-stock-edges-up-after-hours-as-google-launches-titanium-cyber-model%2f&c=6876091486650862244&mkt=en-us)  
  <sub>CoinCentral, 11h ago</sub>  
  Alphabet (GOOGL) stock rose 2.24% after hours as Google launched Gemini Titanium, a cyber AI model with limited access through Fairwind Beacon.
- [Alphabet stock is down 30% from its high. Here's what I'm doing before 2027.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47b8dec4b128fb025cf3ccc8f63&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2falphabet-stock-is-down-30-from-its-high-heres-what-im-doing-before-2027%2far-AA2jMrU4&c=17582574266757917024&mkt=en-us)  
  <sub>The Motley Fool on MSN, 10h ago</sub>  
  Alphabet's stock sell-off is tied to its legacy business.
- [AMZN, GOOGL, NVDA, MU In Focus: AI Capex Growth To Slow Substantially Next Year, Morningstar Says](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47b8dec4b128fb025cf3ccc8f63&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2famzn-googl-nvda-mu-in-focus-ai-capex-growth-to-slow-substantially-next-year-morningstar-says%2fcNdcBM2Racz&c=7976670571651876763&mkt=en-us)  
  <sub>Stocktwits, 14h ago</sub>  
  The 30% growth pace marks a slowdown from the past two years; capex increased by 82% in 2025 and an estimated 87% in 2026. AI data center buildout faces more risk in 2027 than in any prior year, ...
- ['Buy' Google, Its TPU And Search Business May Beat Expectations](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47b8dec4b128fb025cf3ccc8f63&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978417-buy-google-its-tpu-and-search-business-may-beat-expectations&c=2794924731243192382&mkt=en-us)  
  <sub>Seeking Alpha, 25h ago</sub>  
  Alphabet stock trades below its historical forward earnings multiple and below Microsoft and Amazon, but it remains more expensive than the broader peer median.
- [Undercovered Dozen: Google, Alexandria Real Estate, ServiceNow And More](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47b8dec4b128fb025cf3ccc8f63&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978627-undercovered-stocks-google-alexandria-real-estate-servicenow-and-more&c=10444620974163900369&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  Undercovered stocks span Alphabet's AI stack, ServiceNow's 2027 prospects amid pricing pressure, SentinelOne's 22% growth, and Alexandria's oversupply.
- [What Anthropic's $121 Billion Bill Means For Google Stock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47b8dec4b128fb025cf3ccc8f63&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fanthropics-121-billion-bill-means-113651214.html&c=3193831039088312332&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  If you're asking whether Google stock is a good buy right now, Anthropic's huge computing bill is a real plus, but it's too small to be your reason for buying. We think the better reason is Google's ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 272.96 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 278.74 (-2.1%), 50d 298.67 (-8.6%), 200d 334.25 (-18.3%); 50d below 200d
Momentum: RSI(14) 42.9 | MACD -7.646 vs signal -7.150 (histogram -0.495)
Returns: 1d +2.6% | 5d +0.4% | 1m -2.6% | 3m -21.9%
52-week range: 262.57 - 402.62 (now 7.4% of the way up)
Volatility: ATR(14) 9.71 (3.6% of price) | annualised 20d 46.6%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.36T
Valuation: trailing P/E 14.25 | forward P/E 17.72 | P/B 5.09 | PEG n/a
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
Price target: mean 392.34 (+43.7% vs last close), range 300.00 - 500.00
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

- [MobiKwik Partners with HDB Financial Services to Expand Access to Formal Credit Across Bharat](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47e52d347248eb821fce1385ebb&url=https%3a%2f%2fwww.equitybulls.com%2fnews%2f380738%2fmobikwik-partners-hdb-financial-services-expand-access&c=2328036367806058420&mkt=en-us)  
  <sub>EquityBulls, 31h ago</sub>  
  One MobiKwik Systems Ltd today announced a strategic partnership with HDB Financial Services Ltd to expand access to formal credit, particularly among underserved and underbanked customers across ...
- [HDFC Bank stock: Board adds independent directors](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47e52d347248eb821fce1385ebb&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2fhdfc-bank-stock-board-adds-independent-directors%2f70678705&c=12057267109447966146&mkt=en-us)  
  <sub>Ad Hoc News, 31h ago</sub>  
  The board changes come as the terms of independent directors Sandeep Parekh and M. D. Ranganath approach completion in January 2027. HDFC Bank has also undergone changes in its executive leadership, ...
- [HDFC Life Q1 Earnings](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47e52d347248eb821fce1385ebb&url=https%3a%2f%2feconomictimes.indiatimes.com%2fmarkets%2fhdfc-life-q1-earnings&c=2877384517557349756&mkt=en-us)  
  <sub>The Economic Times, 8h ago</sub>  
  Read hdfc life q1 earnings news, hdfc life q1 earnings updates on the Economic Times. Stay tuned for hdfc life q1 earnings latest updates.
- [Ho Chi Minh City Development Joint Stock Commercial Bank (HDB.VN)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47e52d347248eb821fce1385ebb&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fHDB.VN%2ffinancials%2f&c=4055966515209705985&mkt=en-us)  
  <sub>Yahoo Finance, 32h ago</sub>  
  Perform in-depth fundamental analysis with decades of income statements, balance sheets, and cash flows — all exportable.
- [ICICI Bank makes a leap in the stock market; will it snatch the number-one spot from HDFC Bank?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47e52d347248eb821fce1385ebb&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2ficici-bank-makes-a-leap-in-the-stock-market-will-it-snatch-the-number-one-spot-from-hdfc-bank%2far-AA2jMzSR&c=6053039598145288123&mkt=en-us)  
  <sub>Newspoint on MSN, 10h ago</sub>  
  The Indian private banking sector is set to witness an intriguing contest next year, in 2027. For the first time in about 11 years, the dominance of the country’s largest private lender, HDFC Bank, is ...
- [HDFC Bank Shares Slip After ESG Rating Disclosure](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47e52d347248eb821fce1385ebb&url=https%3a%2f%2fwww.businessworld.in%2farticle%2fhdfc-bank-shares-slip-after-esg-rating-disclosure-638723&c=545287882091371443&mkt=en-us)  
  <sub>BW Businessworld, 21h ago</sub>  
  HDFC Bank shares trade near Rs 874 after NSE Sustainability assigns an ESG score of 73; the bank says it did not commission it.
- [HDFC Bank shares slips as ESG Rating disclosed, stock hovers near ₹874](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47e52d347248eb821fce1385ebb&url=https%3a%2f%2fwww.thehindubusinessline.com%2fmarkets%2fstock-markets%2fhdfc-bank-slips-as-esg-rating-disclosed-stock-hovers-near-874%2farticle71826164.ece&c=5091638672949794644&mkt=en-us)  
  <sub>The Hindu BusinessLine, 22h ago</sub>  
  The bank said NSE Sustainability has assigned it an ESG rating of “73”, which the rating agency had intimated to the exchanges on December 15.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.48 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 28.18 (+1.1%), 50d 25.46 (+11.9%), 200d 24.88 (+14.5%); 50d above 200d
Momentum: RSI(14) 61.9 | MACD 0.845 vs signal 0.994 (histogram -0.149)
Returns: 1d +0.0% | 5d +2.7% | 1m +8.5% | 3m +23.0%
52-week range: 21.36 - 36.54 (now 46.9% of the way up)
Volatility: ATR(14) 0.60 (2.1% of price) | annualised 20d 28.2%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 146.53B
Valuation: trailing P/E 18.37 | forward P/E 19.81 | P/B 11.34 | PEG n/a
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
Price target: mean 31.80 (+11.7% vs last close), range 26.20 - 36.00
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

- [The safe VYM dividend fund retirees love has 6% of its money in one chip stock that's already fallen 27%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47cb82e4787ae082bb4a237d9bc&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fthe-safe-vym-dividend-fund-retirees-love-has-6-of-its-money-in-one-chip-stock-that-s-already-fallen-27%2far-AA2jI3av&c=6932948748214705446&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 27h ago</sub>  
  Quick ReadVYM, the retiree income favorite, makes Broadcom its largest holding at 6%, nearly double JPMorgan's weight, because the fund weights by market value.On a $1 million VYM stake, Broadcom's 27 ...
- [JPMorgan sees $140 billion in stock buying as global funds prepare for a year-end market rally](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47cb82e4787ae082bb4a237d9bc&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fworld%2fjpmorgan-sees-140-billion-in-stock-buying-as-global-funds-prepare-for-a-year-end-market-rally%2far-AA2jLymv&c=9253488177725019235&mkt=en-us)  
  <sub>Hindustan Times on MSN, 11h ago</sub>  
  JPMorgan expects $140 billion in stock buying as global funds rebalance portfolios, raising hopes of a year-end stock market rally despite market concerns.
- [JPMorgan Strategists See $140 Billion Stock Buying Into Year End](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47cb82e4787ae082bb4a237d9bc&url=https%3a%2f%2fwww.bloomberg.com%2fnews%2farticles%2f2026-12-17%2fjpmorgan-strategists-see-140-billion-stock-buying-into-year-end&c=1980886267577356475&mkt=en-us)  
  <sub>Bloomberg, 13h ago</sub>  
  Global stocks look set to receive a last-minute driver for a year-end rally as fund managers overhaul their portfolios in the final days of this quarter.
- [2027 Stock Market Outlook: Wall Street S&P 500 Targets from Goldman, JPMorgan and More](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47cb82e4787ae082bb4a237d9bc&url=https%3a%2f%2faroundprague.cz%2fen%2fnews%2feconomy%2f2027-stock-market-outlook-wall-street-s-p-500-targets-from-goldman-jpmorgan-and&c=9335936918242830741&mkt=en-us)  
  <sub>Around Prague, 25h ago</sub>  
  Where Wall Street strategists see the S&P 500 at the end of 2027: targets from J.P. Morgan, Goldman, Morgan Stanley, BofA and UBS, plus key risks and themes.
- [Medicare agency chief missed ethics deadline to sell JPMorgan shares](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47cb82e4787ae082bb4a237d9bc&url=https%3a%2f%2ftradersunion.com%2fnews%2fregulators%2fshow%2f4740104-medicare-ethics-jpmorgan-shares-deadline%2f&c=18144269990101249938&mkt=en-us)  
  <sub>tradersunion, 25h ago</sub>  
  CMS chief Mehmet Oz missed an ethics deadline to sell JPMorgan shares, held stock until 2026 and sold Ohio hospital bonds as he announced rural health funding.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 295.04 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 311.56 (-5.3%), 50d 326.90 (-9.7%), 200d 325.62 (-9.4%); 50d above 200d
Momentum: RSI(14) 30.2 | MACD -9.991 vs signal -7.907 (histogram -2.083)
Returns: 1d +1.0% | 5d -2.7% | 1m -10.6% | 3m -15.6%
52-week range: 282.84 - 365.18 (now 14.8% of the way up)
Volatility: ATR(14) 7.14 (2.4% of price) | annualised 20d 23.0%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 783.51B
Valuation: trailing P/E 12.38 | forward P/E 11.51 | P/B 2.23 | PEG n/a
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
Price target: mean 371.83 (+26.0% vs last close), range 312.00 - 425.00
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

- [Eli Lilly (LLY) stock declines while market improves: Some information for investors](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47fcc16485f8e2725ec6aed4305&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fother%2feli-lilly-lly-stock-declines-while-market-improves-some-information-for-investors%2far-AA2jIQn9&c=18090643223212217058&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 25h ago</sub>  
  Eli Lilly (LLY) closed the most recent trading day at $1,326.09, moving -1.59% from the previous trading session. The stock's performance was behind the S&P 500's daily gain of 1.17%. Meanwhile, the ...
- [Eli Lilly shares hold near $1,320 support with volatility high: weekly analysis](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47fcc16485f8e2725ec6aed4305&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4750960-eli-lilly-falls-3-54percent-this%2f&c=2473797968009243762&mkt=en-us)  
  <sub>tradersunion, 8h ago</sub>  
  Eli Lilly falls 3.54% this week, ending at $1,326.23, as shares weaken while technical indicators point to uncertain short-term direction.
- [Eli Lilly's latest clinical win is surprisingly good news for Pfizer](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47fcc16485f8e2725ec6aed4305&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fother%2feli-lilly-s-latest-clinical-win-is-surprisingly-good-news-for-pfizer%2far-AA2jHR9J&c=13976246601571016418&mkt=en-us)  
  <sub>The Motley Fool on MSN, 27h ago</sub>  
  Eli Lilly’s retatrutide beat Zepbound in a trial, and the weakness it showed, tolerability, could be Pfizer's way into the weight loss market.
- [Why Did Eli Lilly (NYSE:LLY) Shed 1.19% as Pfizer's 2027 Forecast Hit Drug Makers?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47fcc16485f8e2725ec6aed4305&url=https%3a%2f%2fkalkine.com.au%2fnews%2fhealthcare%2fwhy-did-eli-lilly-nyselly-shed-119-as-pfizers-2027-forecast-hit-drug-makers&c=17927942881022558168&mkt=en-us)  
  <sub>kalkine, 23h ago</sub>  
  USD 2.70 to USD 2.90 is the 2027 adjusted EPS guidance from Pfizer, under the roughly USD 2.95 that reports said had been anticipated. USD 1.27 trillion is the company's market value, with a trailing ...
- [This Investor thinks Eli Lilly could be the next Nvidia, as demand for weight-loss drugs expands](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47fcc16485f8e2725ec6aed4305&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fthis-investor-thinks-eli-lilly-could-be-the-next-nvidia-as-demand-for-weight-loss-drugs-expands%2fvi-AA2jJIDO&c=14436678740440754473&mkt=en-us)  
  <sub>CNBC on MSN, 19h ago</sub>  
  Blanke Schein Wealth Management's Robert Schein says Eli Lilly’s lead in weight-loss drugs as a reason to stay bullish, with pills opening up demand among people who would rather skip injections. He ...
- [Clinton County Student Named 2027 Lilly Endowment Community Scholar](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47fcc16485f8e2725ec6aed4305&url=https%3a%2f%2fclintoncountydailynews.com%2fclinton-county-student-named-2027-lilly-endowment-community-scholar%2f&c=6456800930314567717&mkt=en-us)  
  <sub>clintoncountydailynews, 24h ago</sub>  
  The Clinton County Community Foundation is pleased to announce Max Whitlock of Frankfort High School as the recipient of the 2027 Lilly Endowment Community Scholarship. Lilly Scholars are known for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,319.05 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 1,380.90 (-4.5%), 50d 1,347.76 (-2.1%), 200d 1,149.78 (+14.7%); 50d above 200d
Momentum: RSI(14) 38.7 | MACD -3.497 vs signal 9.756 (histogram -13.254)
Returns: 1d -0.9% | 5d -3.7% | 1m -6.8% | 3m +14.4%
52-week range: 851.21 - 1,443.50 (now 79.0% of the way up)
Volatility: ATR(14) 34.92 (2.6% of price) | annualised 20d 24.5%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.17T
Valuation: trailing P/E 42.81 | forward P/E 25.81 | P/B 29.19 | PEG n/a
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
Price target: mean 1,528.23 (+15.9% vs last close), range 960.00 - 1,795.00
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

- [Prediction: $10,000 in MercadoLibre Stock Will Be Worth This Much in 2031](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48542b14e8c951d75b7ff13e92d&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fprediction-10000-in-mercadolibre-stock-will-be-worth-this-much-in-2031%2far-AA2jMdfA&c=9498280974925170501&mkt=en-us)  
  <sub>The Motley Fool on MSN, 9h ago</sub>  
  The stock is down 28% this year, but there are compelling reasons to believe that will change.
- [MercadoLibre: Margin Pressure Today, Widening Moat Tomorrow](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48542b14e8c951d75b7ff13e92d&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978519-mercado-libre-margin-pressure-today-widening-moat-tomorrow&c=11689250510331094467&mkt=en-us)  
  <sub>Seeking Alpha, 16h ago</sub>  
  MercadoLibre is a strong buy for investors with at least a five-year horizon, despite near-term margin pressure and volatility.
- [Buy MercadoLibre While The Market Is Distracted By AI](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48542b14e8c951d75b7ff13e92d&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978540-buy-mercadolibre-while-the-market-is-distracted-by-ai&c=15803668176842471586&mkt=en-us)  
  <sub>Seeking Alpha, 14h ago</sub>  
  The bull case for (MELI) stock: ad growth and lower Brazilian shipping costs support expansion, while credit growth may delay margin recovery.
- [MercadoLibre stock faces Brazil's digital levy from April](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48542b14e8c951d75b7ff13e92d&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2fmercadolibre-stock-faces-brazil-s-digital-levy-from-april%2f70682505&c=12046938164494553085&mkt=en-us)  
  <sub>Ad Hoc News, 9h ago</sub>  
  MercadoLibre is within the scope of Brazil's new framework for large digital businesses with Brazilian taxable revenue. The law allows a substantial employment-related reduction for companies with ...
- [MercadoLibre Inc (MELI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48542b14e8c951d75b7ff13e92d&url=https%3a%2f%2fwww.fidelity.co.uk%2ffactsheet-data%2ffactsheet%2fUS58733R1023-mercadolibre-inc%2fkey-statistics&c=13397433692983812207&mkt=en-us)  
  <sub>Fidelity International, 18h ago</sub>  
  MercadoLibre is the largest e-commerce marketplace in Latin America, with more than 120 million unique active buyers and 1 million active sellers at the end of 2025. The company is roughly split ...
- [MercadoLibre收涨1.68%，成交额9.05亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48542b14e8c951d75b7ff13e92d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkektaa0975797.shtml&c=17171897801665466280&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，MercadoLibre（MELI）收涨1.68%，报1418.38美元，成交额9.05亿美元，市值719.08亿美元。 公司最新财报显示，季度营收107.5亿美元，同比增长45.09%；净利润4.48亿美元，同比增长6.41%。 公司简介 该公司的电子商务产品通过互联网平台实现零售和批发，旨在为用户提供一系列服务以促进商业交易。该公司的地理覆盖范围包括拉丁美洲的约18个国家。该公司 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,420.18 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 1,456.06 (-2.5%), 50d 1,592.50 (-10.8%), 200d 1,726.79 (-17.8%); 50d below 200d
Momentum: RSI(14) 40.4 | MACD -41.299 vs signal -43.337 (histogram 2.038)
Returns: 1d +0.1% | 5d +0.0% | 1m -1.2% | 3m -20.5%
52-week range: 1,355.00 - 2,295.00 (now 6.9% of the way up)
Volatility: ATR(14) 53.28 (3.8% of price) | annualised 20d 38.5%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 72.00B
Valuation: trailing P/E 37.78 | forward P/E 26.81 | P/B 8.78 | PEG n/a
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
Price target: mean 2,129.68 (+50.0% vs last close), range 1,600.00 - 2,700.00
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

- [Bill Gates vs. Elon Musk: Is Microsoft or Tesla the better stock to own in 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4771399477e93ba65ef597e51f2&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fbill-gates-vs-elon-musk-is-microsoft-or-tesla-the-better-stock-to-own-in-2027%2far-AA2jMevI&c=7377890837783209286&mkt=en-us)  
  <sub>The Motley Fool on MSN, 11h ago</sub>  
  Bill Gates and Elon Musk have been feuding, but one of their stocks looks poised to outperform the other.
- [Microsoft’s Satya Nadella Just Poked a Hole in Wall Street’s Trillion-Dollar AI Spending Spree](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4771399477e93ba65ef597e51f2&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f16%2fmicrosofts-satya-nadella-just-poked-a-hole-in-wall-streets-trillion-dollar-ai-spending-spree%2f&c=3659988646657201514&mkt=en-us)  
  <sub>24/7 Wall St., 27h ago</sub>  
  CEO Satya Nadella has questioned a core assumption behind Wall Street’s AI infrastructure boom, the idea that more computing power always pays off. He did it in his Dec. 6 essay, “The Two Frontiers of ...
- [Microsoft Was the One Stock Retirees Never Worried About. It Just Fell 23% in Six Weeks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4771399477e93ba65ef597e51f2&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f16%2fmicrosoft-was-the-one-stock-retirees-never-worried-about-it-just-fell-23-in-six-weeks%2f&c=9391952138350214372&mkt=en-us)  
  <sub>24/7 Wall St., 26h ago</sub>  
  You may own far more Microsoft than you think, spread across funds you assumed kept your risk in check. A quick three-step check shows how much one stock is quietly steering your retirement.
- [Forget OpenAI's IPO Date: Microsoft Investors Have a Bigger Catalyst to Watch](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4771399477e93ba65ef597e51f2&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fforget-openais-ipo-date-microsoft-135500223.html&c=1097726327074798651&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Microsoft stock has fallen over 24% since November amid OpenAI concerns, but Azure's growth and an eventual OpenAI S-1 filing may clarify how linked the two companies really are.
- [Thursday’s Biggest Dividend Stock Calls From Wall Street: Microsoft, Wells Fargo, Devon Energy and More](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4771399477e93ba65ef597e51f2&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fthursday-biggest-dividend-stock-calls-135913406.html&c=747071935762847431&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Morgan Stanley named Microsoft (NASDAQ:MSFT) its large-cap software Top Pick. That was Thursday's most bullish dividend stock call. JPMorgan's downgrade of M&T Bank (NYSE:MTB) to Underweight was the ...
- [MSFT, GOOGL, CAT, MDLZ, BAC, SCHW: Analyst says Wall Street is overlooking these 6 discounted blue-chip giants for 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4771399477e93ba65ef597e51f2&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fmsft-googl-cat-mdlz-bac-schw-analyst-says-wall-street-is-overlooking-these-6-discounted-blue-chip-giants-for-2027%2far-AA2jIOp0&c=11157211285789960211&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 22h ago</sub>  
  Morningstar cites wide competitive advantages, attractive valuations and earnings potential.
- [Elon Musk Denies SpaceX-Broadcom Chip Report — Cathie Wood’s ARK Picks SpaceX Over Microsoft In AI Race](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4771399477e93ba65ef597e51f2&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2felon-musk-denies-spacex-broadcom-chip-report-cathie-wood-ark-spacex-over-microsoft-ai-race%2fcNdc7RyRact&c=4245494180705613450&mkt=en-us)  
  <sub>Stocktwits, 15h ago</sub>  
  ARK futurist Brett Winton named SpaceX among five likely AI survivors, saying Microsoft “seems to have thrown in the towel.” ...
- [Nebius Stock: Vineland Power Delays Push Microsoft Capacity Into 2027 as Baird Cuts Target by 45%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4771399477e93ba65ef597e51f2&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2funternehmensnachrichten%2fnebius-stock-vineland-power-delays-push-microsoft-capacity-into-2027-as-baird-cuts-target-by-45%2f70681982&c=5079941033479165837&mkt=en-us)  
  <sub>Ad Hoc News, 11h ago</sub>  
  Baird downgraded Nebius to "Neutral" today and slashed its price target by 45% to $110, but the market barely blinked. The stock was up 3.8% on Tradegate, and the Wall Street consensus still leans ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 435.26 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 464.67 (-6.3%), 50d 503.16 (-13.5%), 200d 449.17 (-3.1%); 50d above 200d
Momentum: RSI(14) 35.2 | MACD -21.953 vs signal -18.768 (histogram -3.185)
Returns: 1d +3.1% | 5d -1.4% | 1m -14.0% | 3m -11.9%
52-week range: 352.83 - 555.80 (now 40.6% of the way up)
Volatility: ATR(14) 15.12 (3.5% of price) | annualised 20d 35.8%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.23T
Valuation: trailing P/E 22.72 | forward P/E 17.99 | P/B 6.87 | PEG n/a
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
Price target: mean 634.70 (+45.8% vs last close), range 440.00 - 870.00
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

- [NVDA Rallies Ahead Of Lutnick Testimony — Yardeni Research Flags Unresolved Risks Around China, Chip Rentals](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f478e47f4d23b4bb4b457a84f506&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fnvda-rallies-ahead-lutnick-testimony-133843832.html&c=11755697365934050497&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Lawmakers think Secretary Lutnick was aware that Megaspeed executive Alice Huang had apparently been sought out by the Chinese government, Senator Mike Rounds told CNBC.
- [Will Nvidia be a $5 trillion stock again in 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f478e47f4d23b4bb4b457a84f506&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fwill-nvidia-be-a-5-trillion-stock-again-in-2027%2far-AA2jHW0x&c=17179407080106533440&mkt=en-us)  
  <sub>The Motley Fool on MSN, 27h ago</sub>  
  The odds are in its favor, even as the stock continues to sink in late 2026.
- [Nvidia: Buy Ahead Of The U.S. Government (Rating Upgrade)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f478e47f4d23b4bb4b457a84f506&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978622-nvidia-buy-ahead-of-the-us-government-upgrade&c=15029751896882051445&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  Nvidia Corporation trades at 7.42x FY2028 consensus earnings and roughly 0.11x forward PEG, despite robust growth and long-term customer agreements.
- [Is Trump negotiating US stake in Nvidia? Expert says ‘Jensen gets protection, Washington gets a piece’ as NVDA loses nearly 50% in 50 trading days](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f478e47f4d23b4bb4b457a84f506&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fis-trump-negotiating-us-stake-in-nvidia-expert-says-jensen-gets-protection-washington-gets-a-piece-as-nvda-loses-nearly-50-in-50-trading-days%2far-AA2jMydB&c=8606487904263977451&mkt=en-us)  
  <sub>Benzinga on MSN, 10h ago</sub>  
  Nvidia Corp. (NASDAQ:NVDA) shares have lost nearly half their value in 50 trading sessions, and Nicholas Mugalli, founder and CEO of World Trade Securities, believes President Donald Trump could be ...
- [Michael Burry Is Eyeing the ‘Other Side’ of Cathie Wood’s NVIDIA Sale, and the Stock Is Climbing 5%. Here’s What It Means for a 65-Year-Old With $250,000 in NVIDIA](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f478e47f4d23b4bb4b457a84f506&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f17%2fmichael-burry-is-eyeing-the-other-side-of-cathie-woods-nvidia-sale-and-the-stock-is-climbing-5-heres-what-it-means-for-a-65-year-old-with-250000-in-nvidia%2f&c=576775726925618539&mkt=en-us)  
  <sub>24/7 Wall St., 8h ago</sub>  
  Michael Burry is publicly weighing the opposite side of Cathie Wood’s latest trade in NVIDIA (NASDAQ:NVDA | NVDA Price Prediction), and the chipmaker is rallying as he does. NVIDIA stock is at $129.04 ...
- [History favors Nvidia bulls: The stock's past 50% drops all ended in recovery](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f478e47f4d23b4bb4b457a84f506&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticle%2fhistory-favors-nvidia-bulls-the-stocks-past-50-drops-all-ended-in-recovery-232154950.html&c=4071603563067138352&mkt=en-us)  
  <sub>Yahoo Finance, 23h ago</sub>  
  During the dot-com bust, Nvidia suffered two separate 50%-plus declines, including a 67.8% plunge. In 2002, the stock cratered 89.7%. During the financial crisis, it lost 85.1%. The 2018 sell-off ...
- [Michael Burry Swapped His Last NVIDIA Puts for Long-Dated Calls. Today NVDA Stock Is Up 4%, Even as Burry Warns of an ‘Extended Bear Market’](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f478e47f4d23b4bb4b457a84f506&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f16%2fmichael-burry-swapped-his-last-nvidia-puts-for-long-dated-calls-today-nvda-stock-is-up-4-even-as-burry-warns-of-an-extended-bear-market%2f&c=11236625419673677056&mkt=en-us)  
  <sub>24/7 Wall St., 26h ago</sub>  
  Big Short” investor Michael Burry has switched his last bearish options on NVIDIA (NASDAQ:NVDA | NVDA Price Prediction) for long-dated bullish ones. He’s also warning that the AI selloff could have ...
- [Nvidia: -50% In 50 Days, Now At Major Support - A Complete Look At The Technicals](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f478e47f4d23b4bb4b457a84f506&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978370-nvidia-minus-50-percent-in-50-days-now-at-major-support-a-complete-look-at-the-technicals&c=18322890631584613492&mkt=en-us)  
  <sub>Seeking Alpha, 29h ago</sub>  
  Nvidia Corporation has fallen 51% in 50 days, pricing in substantial bad news as sentiment and positioning overwhelm fundamentals. We see solid support at $110–$118, reinforced by the monthly 50-SMA, ...
- [Nvidia Stock Price Prediction 2026, 2027-2040: Can NVDA Become the First $6 Trillion AI Giant](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f478e47f4d23b4bb4b457a84f506&url=https%3a%2f%2fcoinpedia.org%2fstock-price-prediction%2fnvidia-nvda-stock-price-prediction%2f&c=10376749751217056222&mkt=en-us)  
  <sub>coinpedia, 30h ago</sub>  
  Nvidia Corp. (NASDAQ: NVDA) remains one of the biggest beneficiaries of the AI boom, but its latest rally has faced a sharp reversal as investors reassess technology valuations and the returns on ...
- [Stock Market Today, Dec. 16: Nvidia Rises After Beijing Readout on Expanded Chip Exports](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f478e47f4d23b4bb4b457a84f506&url=https%3a%2f%2fwww.fool.com%2fcoverage%2fstock-market-today%2f2026%2f12%2f16%2fstock-market-today-dec-16-nvidia-rises-after-beijing-readout-on-expanded-chip-exports%2f&c=11806669888339340804&mkt=en-us)  
  <sub>The Motley Fool, 25h ago</sub>  
  On Dec. 16, 2026, Nvidia shares climbed as chipmakers rallied on renewed AI momentum, with investors now watching for upcoming earnings guidance.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 132.91 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 139.39 (-4.6%), 50d 175.83 (-24.4%), 200d 199.12 (-33.3%); 50d below 200d
Momentum: RSI(14) 40.6 | MACD -14.119 vs signal -14.912 (histogram 0.793)
Returns: 1d +7.8% | 5d +5.8% | 1m -14.5% | 3m -40.2%
52-week range: 119.22 - 239.24 (now 11.4% of the way up)
Volatility: ATR(14) 9.28 (7.0% of price) | annualised 20d 140.7%
Volume: 0.21x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.19T
Valuation: trailing P/E 14.28 | forward P/E 8.00 | P/B 11.99 | PEG n/a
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
Price target: mean 232.07 (+74.6% vs last close), range 135.00 - 350.00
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

- [Is Novo Nordisk the cheapest way to own the obesity boom? Here's my honest take](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f480b2154fa0b68ece83cd0efaed&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fis-novo-nordisk-the-cheapest-way-to-own-the-obesity-boom-here-s-my-honest-take%2far-AA2jLDNA&c=16659636895400226628&mkt=en-us)  
  <sub>The Motley Fool on MSN, 14h ago</sub>  
  Novo Nordisk is cheap, but investors need to understand the risks before investing.
- [Novo Nordisk: Catalysts For A Breakout](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f480b2154fa0b68ece83cd0efaed&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978389-novo-nordisk-catalysts-for-a-breakout&c=17614778910564979531&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  Novo Nordisk remains below trend; $43 marks resistance, CagriSema may be priced in, and Wegovy pills could reach more than 20 markets by first-half 2027.
- [Novo Nordisk stock just crashed! (again)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f480b2154fa0b68ece83cd0efaed&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fnovo-nordisk-stock-just-crashed-again%2fvi-AA2jKLrP&c=11546341313812338877&mkt=en-us)  
  <sub>YouTube on MSN, 15h ago</sub>  
  🚀 Access Tickerdata and my Spreadsheets: 💰 Get $30 off and a 7 day free trial to Seeking Alpha: 🔥 Join my newsletter! In this video, we analyze Novo Nordisk stock. Let me know your thoughts in the ...
- [Novo Resources gears up for Pilbara gold drilling as Wyloo delivers high-grade antimony results](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f480b2154fa0b68ece83cd0efaed&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2fnovo-resources-gears-pilbara-gold-231300688.html&c=7858321399966041331&mkt=en-us)  
  <sub>Yahoo Finance, 23h ago</sub>  
  Novo Resources Corp (TSX:NVO, OTCQX:NSRPF, ASX:NVO) is gearing up for a busy start to 2027, advancing drilling preparations at its Teichman and flagship Egina gold projects in Western Australia while ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.79 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 40.37 (-1.4%), 50d 39.96 (-0.4%), 200d 42.57 (-6.5%); 50d below 200d
Momentum: RSI(14) 45.9 | MACD -0.078 vs signal 0.093 (histogram -0.171)
Returns: 1d +0.5% | 5d -1.9% | 1m -2.2% | 3m -8.0%
52-week range: 35.29 - 63.98 (now 15.7% of the way up)
Volatility: ATR(14) 0.95 (2.4% of price) | annualised 20d 27.2%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 175.11B
Valuation: trailing P/E 10.07 | forward P/E 11.32 | P/B 5.36 | PEG n/a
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
Price target: mean 44.60 (+12.1% vs last close), range 38.39 - 62.39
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

- [Procter & Gamble: A Gamble At The Current Price - Strong Sell Confirmed](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4866b864731a02cbd191cee583e&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978311-procter-and-gamble-a-gamble-at-the-current-price-strong-sell-confirmed&c=12659265994569520415&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Procter & Gamble's 4% organic sales growth was volume-led, but core gross margin fell 150 basis points; fiscal 2027 organic growth guidance remains 1–3%.
- [Procter & Gamble: Time To Prove If Progress Is Here To Stay](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4866b864731a02cbd191cee583e&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978331-procter-and-gamble-time-to-prove-if-progress-is-here-to-stay&c=13578094549251131066&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Procter & Gamble's market-share gains and target for up to $10 billion in productivity savings contrast with slow earnings growth and a 26x trailing P/E.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 171.81 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 173.10 (-0.7%), 50d 166.52 (+3.2%), 200d 151.39 (+13.5%); 50d above 200d
Momentum: RSI(14) 52.2 | MACD 1.823 vs signal 2.707 (histogram -0.883)
Returns: 1d -0.6% | 5d -1.1% | 1m +0.1% | 3m +17.4%
52-week range: 138.04 - 177.08 (now 86.5% of the way up)
Volatility: ATR(14) 2.75 (1.6% of price) | annualised 20d 12.8%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 398.22B
Valuation: trailing P/E 25.88 | forward P/E 23.09 | P/B 7.33 | PEG n/a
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
Price target: mean 180.39 (+5.0% vs last close), range 151.00 - 205.00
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

- [Royal Bank of Canada](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47dc8944c9c801ed9319d1dd78c&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2fry-stock&c=11976161703954177623&mkt=en-us)  
  <sub>Business Insider, 32h ago</sub>  
  Latest quote: 178.00 +0.71 (+0.40%) No data available Try again later Royal Bank of Canada is one of the two largest banks in Canada, with around CAD 2.5 trillion in assets at the end of July 2026. It ...
- [Royal Bank Of Canada RY Stock Forecast & Price Target](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47dc8944c9c801ed9319d1dd78c&url=https%3a%2f%2ffinance.yahoo.com%2fresearch%2fstock-forecast%2fRY%2f&c=1455106616616585184&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  U.S. stocks are trading near record highs - but despite the strong performance, they are being bested by global emerging stocks. A leading industrialized global stock market index, the ETF EAFE (EFA), ...
- [Royal Bank of Canada schließt die Übernahme von Yarra Capital Management ab](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47dc8944c9c801ed9319d1dd78c&url=https%3a%2f%2fwww.prnewswire.com%2fnews-releases%2froyal-bank-of-canada-schlieWt-die-ubernahme-von-yarra-capital-management-ab-302970439.html&c=11642437435897422982&mkt=en-us)  
  <sub>PR Newswire, 15h ago</sub>  
  Die Royal Bank of Canada (RBC) (TSX:RY) (NYSE:RY) gab heute den Abschluss der Übernahme von Yarra Capital Management Limited (Yarra) ...
- [Royal Bank of Canada voltooit de overname van Yarra Capital Management](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f47dc8944c9c801ed9319d1dd78c&url=https%3a%2f%2fwww.prnewswire.com%2fnews-releases%2froyal-bank-of-canada-voltooit-de-overname-van-yarra-capital-management-302970452.html&c=14238307382019853087&mkt=en-us)  
  <sub>PR Newswire, 15h ago</sub>  
  Royal Bank of Canada (RBC) (TSX:RY) (NYSE:RY) heeft vandaag bekendgemaakt dat het de overname heeft afgerond van Yarra Capital ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 178.19 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 185.26 (-3.8%), 50d 194.15 (-8.2%), 200d 192.89 (-7.6%); 50d above 200d
Momentum: RSI(14) 32.1 | MACD -4.800 vs signal -4.094 (histogram -0.706)
Returns: 1d +0.5% | 5d -1.6% | 1m -9.3% | 3m -12.4%
52-week range: 157.85 - 217.87 (now 33.9% of the way up)
Volatility: ATR(14) 3.61 (2.0% of price) | annualised 20d 22.2%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 245.17B
Valuation: trailing P/E 15.58 | forward P/E 13.99 | P/B 2.59 | PEG n/a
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
Ratings: 4 strong buy, 6 buy, 5 hold, 0 sell, 0 strong sell
Price target: mean 203.38 (+14.1% vs last close), range 182.52 - 220.32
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

- [以色列股市ETF前十大重仓股占比53.4569%，第一大重仓股为Teva Pharmaceutical Industries Limited ORD](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4813ac64f1d9e9e55c6cbab0faa&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fetfzcg%2f2026-12-17%2fdoc-inkekszv1636386.shtml&c=14158275296815202382&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  数据显示，以色列股市ETF前十大重仓股合计占基金资产的53.4569%。 其中，第一大重仓股为Teva Pharmaceutical Industries Limited ORD，持仓占比12.1193%；第二大重仓股为Bank Leumi Le Israel BM ORD，占比8.6331%；第三大重仓股为Bank Hapoalim B.M. ORD，占比7.5983%。 此外，前十大重仓股还包 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.15 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 39.21 (-0.1%), 50d 40.59 (-3.5%), 200d 35.73 (+9.6%); 50d above 200d
Momentum: RSI(14) 46.9 | MACD -0.610 vs signal -0.604 (histogram -0.006)
Returns: 1d +0.2% | 5d +5.2% | 1m -8.1% | 3m +0.4%
52-week range: 28.35 - 44.50 (now 66.9% of the way up)
Volatility: ATR(14) 1.27 (3.3% of price) | annualised 20d 41.9%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 45.69B
Valuation: trailing P/E 91.06 | forward P/E 12.53 | P/B 5.73 | PEG n/a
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
Price target: mean 50.54 (+29.1% vs last close), range 42.12 - 57.00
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

- [Toyota Motor Corporation (TM) stock falls amid market uptick: What investors need to know](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f484f07840f2bf990f06c435887e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fautos%2fgeneral%2ftoyota-motor-corporation-tm-stock-falls-amid-market-uptick-what-investors-need-to-know%2far-AA2jIcct&c=11635606498143752733&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 25h ago</sub>  
  In the latest trading session, Toyota Motor Corporation (TM) closed at $202.59, marking a -3.07% move from the previous day. The stock's change was less than the S&P 500's daily gain of 1.17%. At the ...
- [Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f484f07840f2bf990f06c435887e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2ftm-stock&c=6334363446814354662&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares) stock price, chart, historical prices and key figures from Markets Insider.
- [eXoZymes and Max International Sign Tyferyn(TM) Offtake Agreement, Targeting Human Health Market](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f484f07840f2bf990f06c435887e&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2fexozymes-max-international-sign-tyferyn-211000443.html&c=13057152351595475256&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  Max International becomes the first announced commercial partner for Tyferyn™, ' first human nutraceutical ingredient. * Max International intends to launch two dietary supplements featuring Tyferyn™, ...
- [The 10 Best-Selling SUVs In The US For 2026: Which Models Dominated Sales?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f484f07840f2bf990f06c435887e&url=https%3a%2f%2fcarbuzz.com%2fbest-selling-suv-models-2026%2f&c=3948805324362567704&mkt=en-us)  
  <sub>CarBuzz, 9h ago</sub>  
  The past year was not without its challenges, but these SUVs rose to the occasion as the best sellers in the US - and the winner isn't a Toyota.
- [He Ordered a 2026 Toyota Tacoma and Was Warned of a 60-Day Quality Hold, Then He Found 8 More Frozen Across 4 Dealers](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f484f07840f2bf990f06c435887e&url=https%3a%2f%2fwww.torquenews.com%2f18013%2fhe-ordered-2026-toyota-tacoma-and-was-warned-60-day-quality-hold-then-he-found-8-more-frozen&c=3359775809585827789&mkt=en-us)  
  <sub>Torque News, 31h ago</sub>  
  Quiet port checks for batch parts, software updates, or missing components are stalling incoming pickups without a single federal recall on file, leaving salespeople silent while Toyotathon 0% APR ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 201.72 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 210.78 (-4.3%), 50d 204.51 (-1.4%), 200d 194.62 (+3.6%); 50d above 200d
Momentum: RSI(14) 40.0 | MACD -0.226 vs signal 1.511 (histogram -1.737)
Returns: 1d -0.4% | 5d -2.4% | 1m -5.3% | 3m +5.3%
52-week range: 166.50 - 248.29 (now 43.1% of the way up)
Volatility: ATR(14) 3.95 (2.0% of price) | annualised 20d 24.4%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 236.68B
Valuation: trailing P/E 9.20 | forward P/E 12.78 | P/B 16.05 | PEG n/a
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
Price target: mean 238.08 (+18.0% vs last close), range 230.00 - 253.00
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

- [Stock market today: Dow Jones, S&P 500 futures rise as Trump expands White House AI accord — MU, LEN, NKE, XOM in focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f487e2cb4ca8b51ea36867be6606&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fstock-market-today-dow-jones-s-p-500-futures-rise-as-trump-expands-white-house-ai-accord-mu-len-nke-xom-in-focus%2far-AA2jKZQx&c=3250021690164246345&mkt=en-us)  
  <sub>Newspoint on MSN, 13h ago</sub>  
  U.S. stock futures rose on Thursday, as the Dow Jones, S&P 500, and Nasdaq 100 indices advanced, following Wednesday’s higher close. President Donald Trump said Amazon.com, Inc. (NASDAQ:AMZN) and ...
- [Oil sinks and Exxon Mobil falls 5%. A 68-year-old who bought 2,000 shares the day the Dow replaced it with Salesforce lost $17,000 and is still up $225,000](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f487e2cb4ca8b51ea36867be6606&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2foil-sinks-and-exxon-mobil-falls-5-a-68-year-old-who-bought-2000-shares-the-day-the-dow-replaced-it-with-salesforce-lost-17000-and-is-still-up-225000%2far-AA2jrfM7&c=4613761095385852975&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 27h ago</sub>  
  Quick ReadExxon Mobil (NYSE: XOM) fell 5% on Friday as oil sank 6%, its biggest one-day drop since April 2025. It still trades at almost four times its price on Aug. 31, 2020, the day the Dow replaced ...
- [Exxon, partners approve $13.8B Papua LNG project](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f487e2cb4ca8b51ea36867be6606&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683633-exxon-partners-approve-13_8b-papua-lng-project&c=3903828497204256645&mkt=en-us)  
  <sub>Seeking Alpha, 17h ago</sub>  
  The ExxonMobil-led joint venture made a final investment decision on the Papua LNG project in Papua New Guinea after years of delays, with gross capital costs estimated at $13.85B.
- [ExxonMobil Approves Papua LNG Project with Annual Capacity of 6 Million Tonnes and 2031 Startup Target](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f487e2cb4ca8b51ea36867be6606&url=https%3a%2f%2ffinance.yahoo.com%2fenergy%2farticles%2fexxonmobil-approves-papua-lng-project-112643801.html&c=9869415339533745004&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  ExxonMobil (NYSE:XOM) has reached a final investment decision on the Papua LNG project in Papua New Guinea, targeting approximately 6 million tonnes of annual liquefied natural gas (LNG) production ...
- [Exxon Mobil (XOM) share price](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f487e2cb4ca8b51ea36867be6606&url=https%3a%2f%2feconomictimes.indiatimes.com%2fmarkets%2fus-stocks%2fexxonmobil-holdings-corporation%2fxom&c=7725295780730614059&mkt=en-us)  
  <sub>The Economic Times, 10h ago</sub>  
  Exxon Mobil Corporation, stylized as ExxonMobil, is an American multinational oil and gas corporation headquartered in Irving, Texas. It is the largest direct descendant of John D. Rockefeller's ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 149.14 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 157.91 (-5.6%), 50d 167.48 (-10.9%), 200d 157.51 (-5.3%); 50d above 200d
Momentum: RSI(14) 31.2 | MACD -4.619 vs signal -3.436 (histogram -1.183)
Returns: 1d +1.5% | 5d -7.4% | 1m -10.8% | 3m -8.8%
52-week range: 116.54 - 187.25 (now 46.1% of the way up)
Volatility: ATR(14) 3.56 (2.4% of price) | annualised 20d 25.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 608.38B
Valuation: trailing P/E 15.34 | forward P/E 12.23 | P/B 2.29 | PEG n/a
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
Price target: mean 183.35 (+22.9% vs last close), range 162.00 - 213.00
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

- [Wheat futures fall on dollar strength; US ethanol production hits record high](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4b9b8224f2a8b611cd5170a706c&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fwheat-futures-fall-on-dollar-strength-us-ethanol-production-hits-record-high%2far-AA2jItFX&c=5277612596828993924&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 23h ago</sub>  
  U.S. wheat futures fell sharply Wednesday, as the U.S. dollar index rose to its highest since March 2025, weighing on demand for grain exported from America, while abundant, cheaper supplies from the ...
- [Ahafo Ano North 2028: Why Kwaku Fosu Frimpong's development record is drawing attention](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4b9b8224f2a8b611cd5170a706c&url=https%3a%2f%2fwww.ghanaweb.com%2fGhanaHomePage%2ffeatures%2fAhafo-Ano-North-2028-Why-Kwaku-Fosu-Frimpong-s-development-record-is-drawing-attention-2066332&c=6763468529554322872&mkt=en-us)  
  <sub>GhanaWeb, 31h ago</sub>  
  In Ghanaian politics, few phrases are repeated as often, or delivered with as little conviction, as “people-centred development”. Every election cycle brings a fresh crop of aspirants armed with ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.92 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 26.30 (-1.4%), 50d 26.86 (-3.5%), 200d 27.45 (-5.5%); 50d below 200d
Momentum: RSI(14) 35.7 | MACD -0.230 vs signal -0.209 (histogram -0.021)
Returns: 1d +0.6% | 5d -1.4% | 1m -1.7% | 3m -7.9%
52-week range: 25.44 - 29.49 (now 12.0% of the way up)
Volatility: ATR(14) 0.22 (0.8% of price) | annualised 20d 9.8%
Volume: 0.09x the 20-day average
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
Three-year record: +10.1% a year | beta to the market 0.35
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
Shares outstanding: 27.60M | fund size: 715.53M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [DBC - Invesco DB Commodity Index Tracking Fund ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4a039a24b02b8b549ed833f40c1&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fDBC%2fdividends%2fdividend-growth&c=12110796109242175452&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [商品指数ETF-PowerShares DB收涨0.74%，成交额1627.1万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4a039a24b02b8b549ed833f40c1&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszw6613375.shtml&c=14087397047022411281&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，商品指数ETF-PowerShares DB（DBC）收涨0.74%，报28.61美元，成交额1627.1万美元，市值14.78亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.99 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 29.32 (-1.1%), 50d 31.19 (-7.1%), 200d 30.16 (-3.9%); 50d above 200d
Momentum: RSI(14) 39.0 | MACD -0.624 vs signal -0.639 (histogram 0.015)
Returns: 1d +1.3% | 5d -1.1% | 1m -4.0% | 3m -12.0%
52-week range: 22.36 - 34.10 (now 56.4% of the way up)
Volatility: ATR(14) 0.41 (1.4% of price) | annualised 20d 16.2%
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
Three-year record: +11.7% a year | beta to the market 1.09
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
  Natural gas: 3,811.0 billion cubic feet, -23.0 on the week (a draw), 92% percentile over 52 weeks -- high for the time of year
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 111.40M | fund size: 3.23B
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
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.90 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 90.22 (-0.3%), 50d 91.02 (-1.2%), 200d 93.95 (-4.3%); 50d below 200d
Momentum: RSI(14) 40.7 | MACD -0.325 vs signal -0.355 (histogram 0.030)
Returns: 1d -0.2% | 5d -0.3% | 1m -0.9% | 3m -3.7%
52-week range: 89.72 - 97.74 (now 2.3% of the way up)
Volatility: ATR(14) 0.38 (0.4% of price) | annualised 20d 6.6%
Volume: 0.17x the 20-day average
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
Share count change: 1 week: -0.1% (-12.92M) over 7d | 1 month: +0.2% (24.38M) over 30d | 3 months: -6.8% (-984.27M) over 90d
Shares outstanding: 149.15M | fund size: 13.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming EMB)

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Is the U.S. Stock Rally Just a Flash in the Pan? CCC-Rated Junk Bond Spreads Surge Past Three-Year High](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49d74734c5c84118c376adda3fa&url=https%3a%2f%2ffinance.biggo.com%2fnews%2f4b2d7111-39d0-4969-bc9c-835aaec33b2f&c=11852033178587070951&mkt=en-us)  
  <sub>finance.biggo, 21h ago</sub>  
  U.S. stocks rallied broadly on Wednesday as AI-related trades recovered, but the bond market's alarm bells kept ringing, with credit spreads ...
- [iShares iBoxx $ High Yield Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49d74734c5c84118c376adda3fa&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-high-yield-corporate-bond-etf-us4642885135&c=11187015671166576047&mkt=en-us)  
  <sub>Insider, 8h ago</sub>  
  Live iShares iBoxx $ High Yield Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares iBoxx $ High Yield Corporate Bond ETF (HYG)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49d74734c5c84118c376adda3fa&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fHYG%2fseasonality%2f&c=16721437586712826717&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [iShares Interest Rate Hedged High Yield Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49d74734c5c84118c376adda3fa&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dHYGH%3aNYS&c=14268048453760237085&mkt=en-us)  
  <sub>Financial Times, 26h ago</sub>  
  The investment seeks to track the investment results of the BlackRock Interest Rate Hedged High Yield Bond Index designed to mitigate the interest rate risk of a portfolio composed of U.S. dollar- ...
- [债券指数ETF-iShares iBoxx高收益公司债收涨0.01%，成交额30.17亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49d74734c5c84118c376adda3fa&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszv1582509.shtml&c=13882970457278670301&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，债券指数ETF-iShares iBoxx高收益公司债（HYG）收涨0.01%，报76.08美元，成交额30.17亿美元，市值179.09亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.11 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 76.30 (-0.2%), 50d 76.79 (-0.9%), 200d 78.82 (-3.4%); 50d below 200d
Momentum: RSI(14) 39.5 | MACD -0.234 vs signal -0.245 (histogram 0.011)
Returns: 1d +0.0% | 5d +0.2% | 1m -0.7% | 3m -3.1%
52-week range: 75.95 - 81.18 (now 3.2% of the way up)
Volatility: ATR(14) 0.24 (0.3% of price) | annualised 20d 3.3%
Volume: 0.11x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 195.60M | fund size: 14.89B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [IEF - iShares 7-10 Year Treasury Bond ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f497c8e5470cb75db24e5be65c65&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fIEF%2fdividends%2fdividend-growth&c=3282545584341317562&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [iShares 7-10 Year Treasury Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f497c8e5470cb75db24e5be65c65&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-7-10-year-treasury-bond-etf-us4642874402&c=13676717338268924211&mkt=en-us)  
  <sub>Insider, 28h ago</sub>  
  Live iShares 7-10 Year Treasury Bond ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.29 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 91.35 (-0.1%), 50d 90.95 (+0.4%), 200d 92.99 (-1.8%); 50d below 200d
Momentum: RSI(14) 50.3 | MACD 0.195 vs signal 0.144 (histogram 0.051)
Returns: 1d -0.5% | 5d -0.3% | 1m +1.0% | 3m +0.5%
52-week range: 88.92 - 97.99 (now 26.1% of the way up)
Volatility: ATR(14) 0.48 (0.5% of price) | annualised 20d 7.2%
Volume: 0.07x the 20-day average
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
Three-year record: +2.3% a year | beta to the market 1.20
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 146.00M | fund size: 13.33B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Russell 2000 today: What small-cap investors need to know before the opening bell](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48d0b974a9ca73d303c4fe23ee2&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2frussell-2000-today-what-small-cap-investors-need-to-know-before-the-opening-bell%2far-AA2jMQ8w&c=8687250830259705762&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 8h ago</sub>  
  Quick ReadIWM jumped about 1% premarket to roughly $261 after a 4% weekly slide, but small caps need cheaper borrowing to join the tech rally.Micron's earnings are fueling tech optimism, yet the large ...
- [Can the Santa Claus Rally Break Its Three-Year Losing Streak?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48d0b974a9ca73d303c4fe23ee2&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fsanta-claus-rally-break-three-163000835.html&c=8751187426826250319&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  After three straight misses, investors watch for a 2026 Santa Claus rally amid Fed rate hikes and AI concerns. SPY, RSP and IWM ETFs may reveal how broad any rally truly is.
- [iShares Russell 2000 ETF (IWM)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48d0b974a9ca73d303c4fe23ee2&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fIWM%2fseasonality%2f&c=12146252555829667385&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 261.45 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 267.71 (-2.3%), 50d 273.24 (-4.3%), 200d 280.03 (-6.6%); 50d below 200d
Momentum: RSI(14) 40.2 | MACD -3.892 vs signal -2.749 (histogram -1.143)
Returns: 1d +1.1% | 5d -1.0% | 1m -2.8% | 3m -8.0%
52-week range: 239.61 - 305.09 (now 33.4% of the way up)
Volatility: ATR(14) 4.88 (1.9% of price) | annualised 20d 25.3%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.37 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.1% above the current prices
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
Shares outstanding: 281.05M | fund size: 73.48B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ Investment Grade Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49cb3fa466fa15a506dffc68b03&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-investment-grade-corporate-bond-etf-us4642872422&c=7135113393734162226&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live iShares iBoxx $ Investment Grade Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares Inflation Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49cb3fa466fa15a506dffc68b03&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDI%3aASE&c=12206206231932164450&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [债券指数ETF-iShares iBoxx投资级公司债收跌0.4%，成交额33.15亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49cb3fa466fa15a506dffc68b03&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszv1577982.shtml&c=16819155980191961205&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，债券指数ETF-iShares iBoxx投资级公司债（LQD）收跌0.4%，报103.65美元，成交额33.15亿美元，市值345.15亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.29 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 103.57 (-0.3%), 50d 103.55 (-0.2%), 200d 106.48 (-3.0%); 50d below 200d
Momentum: RSI(14) 45.6 | MACD 0.016 vs signal -0.010 (histogram 0.026)
Returns: 1d -0.3% | 5d -0.4% | 1m +0.5% | 3m -1.3%
52-week range: 101.83 - 111.72 (now 14.8% of the way up)
Volatility: ATR(14) 0.49 (0.5% of price) | annualised 20d 5.7%
Volume: 0.04x the 20-day average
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
Three-year record: +2.5% a year | beta to the market 1.23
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 293.50M | fund size: 30.32B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Can the Santa Claus Rally Break Its Three-Year Losing Streak?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f488f95b4b2fb9319092d9265e27&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fsanta-claus-rally-break-three-163000835.html&c=8751187426826250319&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  After three straight misses, investors watch for a 2026 Santa Claus rally amid Fed rate hikes and AI concerns. SPY, RSP and IWM ETFs may reveal how broad any rally truly is.
- [Invesco S&P 500 Equal Weight ETF (RSP)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f488f95b4b2fb9319092d9265e27&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fRSP%2fseasonality%2f&c=6947420566807144314&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [Invesco S&P 500 Equal Weight ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f488f95b4b2fb9319092d9265e27&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2frsp-stock&c=499538174750068153&mkt=en-us)  
  <sub>Insider, 12h ago</sub>  
  Live Invesco S&P 500 Equal Weight ETF stock price, chart, historical prices and key figures from Markets Insider.
- [This Time the Rally Holds, as Tech Leads the S&P 500 to Its Best Day in Nearly Three Weeks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f488f95b4b2fb9319092d9265e27&url=https%3a%2f%2fpro.thestreet.com%2fmarket-commentary%2fthis-time-the-rally-holds-as-tech-leads-the-sp-500-to-its-best-day-in-nearly-three-weeks&c=3693294534302005682&mkt=en-us)  
  <sub>TheStreet Pro, 24h ago</sub>  
  The S&P 500 rose 1.2% and the Nasdaq-100 2% as chip stocks surged on Micron’s Apple deal and China’s readout of Trump’s comments on exporting more US chips, but yields rose and the dollar hit its ...
- [Wednesday’s Charts – Bulls Defend the November Low as the Dollar Breaks Out](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f488f95b4b2fb9319092d9265e27&url=https%3a%2f%2fpro.thestreet.com%2fmarket-commentary%2fwednesdays-charts-bulls-defend-the-november-low-as-the-dollar-breaks-out&c=16227338917825355066&mkt=en-us)  
  <sub>TheStreet Pro, 23h ago</sub>  
  The S&P 500 turned higher just 3 points above its November 20 low and the dollar broke above its downtrend line from 2022, but NYSE positive volume was weak for the gain.
- [平均加权指数ETF-Rydex S&P收涨0.73%，成交额23.15亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f488f95b4b2fb9319092d9265e27&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszv1573119.shtml&c=2640814366721232498&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，平均加权指数ETF-Rydex S&P（RSP）收涨0.73%，报208.96美元，成交额23.15亿美元，市值1013.88亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 210.36 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 214.53 (-1.9%), 50d 216.13 (-2.7%), 200d 210.31 (+0.0%); 50d above 200d
Momentum: RSI(14) 40.5 | MACD -1.816 vs signal -0.852 (histogram -0.965)
Returns: 1d +0.7% | 5d -0.9% | 1m -2.5% | 3m -0.9%
52-week range: 188.07 - 223.33 (now 63.2% of the way up)
Volatility: ATR(14) 3.10 (1.5% of price) | annualised 20d 19.4%
Volume: 0.11x the 20-day average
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
Three-year record: +11.7% a year | beta to the market 0.75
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
Weighted price target: -2.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 155.55M | fund size: 32.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares 1-3 Year Treasury Bond ETF (SHY)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f495bb9242b791105ad522e2d75f&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fSHY%2flatest-news%2f&c=5990724929936088010&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [债券指数ETF-iShares Barclays 1-3年国收平，成交额4.35亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f495bb9242b791105ad522e2d75f&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkektaa0981339.shtml&c=9455438541686536816&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，债券指数ETF-iShares Barclays 1-3年国（SHY）收平，报81.5美元，成交额4.35亿美元，市值266.91亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.39 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 81.39 (-0.0%), 50d 81.38 (+0.0%), 200d 81.86 (-0.6%); 50d below 200d
Momentum: RSI(14) 50.3 | MACD 0.007 vs signal -0.011 (histogram 0.018)
Returns: 1d -0.1% | 5d +0.1% | 1m +0.1% | 3m +0.2%
52-week range: 81.05 - 83.18 (now 15.7% of the way up)
Volatility: ATR(14) 0.12 (0.2% of price) | annualised 20d 2.4%
Volume: 0.08x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 209.30M | fund size: 17.03B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares TIPS Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49ac4bb404e937e9aa6bd470459&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dTIP&c=9593655703374961899&mkt=en-us)  
  <sub>FT Markets, 32h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [iShares $ TIPS UCITS ETF USD (Acc)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49ac4bb404e937e9aa6bd470459&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dIDTP%3aLSE%3aUSD&c=746593439453282799&mkt=en-us)  
  <sub>Financial Times, 13h ago</sub>  
  The investment objective of this Fund is to provide investors with a total return, taking into account both capital and income returns, which reflects the return of the Bloomberg US Government ...
- [PIMCO 15+ Year U.S. TIPS Index Exchange-Traded Fund](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f49ac4bb404e937e9aa6bd470459&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fpimco-15-year-us-tips-index-exchange-traded-fund-us72201r3049&c=13138878103676909192&mkt=en-us)  
  <sub>Insider, 20h ago</sub>  
  Live PIMCO 15+ Year U.S. TIPS Index Exchange-Traded Fund price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.67 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 104.93 (-0.2%), 50d 105.29 (-0.6%), 200d 107.93 (-3.0%); 50d below 200d
Momentum: RSI(14) 44.8 | MACD -0.139 vs signal -0.186 (histogram 0.047)
Returns: 1d -0.2% | 5d -0.3% | 1m -0.2% | 3m -0.6%
52-week range: 103.90 - 111.88 (now 9.6% of the way up)
Volatility: ATR(14) 0.37 (0.4% of price) | annualised 20d 6.1%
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 177.70M | fund size: 18.60B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Amplify TLT U.S. Treasury 12% Option Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4993e85430997c29730bea1644e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2famplify-tlt-us-treasury-12percent-option-income-etf-us0321085161&c=9348989439065450400&mkt=en-us)  
  <sub>Business Insider, 27h ago</sub>  
  Amplify TLT U.S. Treasury 12% Option Income ETF price chart Latest quote: 19.36-0.13 (-0.64%) No data available Try again later Snapshot Updated Dec 16, 2026 03:01:01 PM ET Historical Prices No data ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.75 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 81.13 (-0.5%), 50d 80.69 (+0.1%), 200d 83.39 (-3.2%); 50d below 200d
Momentum: RSI(14) 47.7 | MACD 0.237 vs signal 0.181 (histogram 0.056)
Returns: 1d -1.1% | 5d -1.0% | 1m +1.5% | 3m -0.6%
52-week range: 77.11 - 90.82 (now 26.6% of the way up)
Volatility: ATR(14) 0.78 (1.0% of price) | annualised 20d 12.9%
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
Three-year record: -2.0% a year | beta to the market 2.28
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
Shares outstanding: 109.70M | fund size: 8.86B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Dollar Breakout Above 106? These ETFs Could Benefit From a Hawkish Fed and a Stronger Greenback in 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ba5f7a42b4ab4b14da0375decd&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcurrencies%2farticles%2fdollar-breakout-above-106-etfs-193007393.html&c=6649654622453226171&mkt=en-us)  
  <sub>Yahoo Finance, 27h ago</sub>  
  Quick Read The U.S. dollar index is trading around 105.50, and XS.com’s Simon-Peter Massabni sees 106 as the key level to watch. He says Fed rate projections and tensions near the Strait of Hormuz are ...
- [US dollar ETF (UUP) hits new 52-week high](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ba5f7a42b4ab4b14da0375decd&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fus-dollar-etf-uup-hits-new-52-week-high%2far-AA2jHACL&c=6531380934319652678&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 32h ago</sub>  
  For investors seeking momentum, Invesco DB US Dollar Index Bullish ETF UUP is probably on the radar now. The fund just hit a 52-week high and has risen 14.89% from its 52-week low price of $26.40 per ...
- [美元ETF-PowerShares DB收涨0.79%，成交额6150.93万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ba5f7a42b4ab4b14da0375decd&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszv1630999.shtml&c=13157309686472095262&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，美元ETF-PowerShares DB（UUP）收涨0.79%，报30.5美元，成交额6150.93万美元，市值5.99亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.42 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 29.97 (+1.5%), 50d 29.45 (+3.3%), 200d 28.36 (+7.3%); 50d above 200d
Momentum: RSI(14) 71.5 | MACD 0.278 vs signal 0.252 (histogram 0.025)
Returns: 1d -0.2% | 5d +0.5% | 1m +3.0% | 3m +7.2%
52-week range: 26.47 - 30.50 (now 98.1% of the way up)
Volatility: ATR(14) 0.14 (0.5% of price) | annualised 20d 6.4%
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
Three-year record: +6.1% a year | beta to the market -13.21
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
Share count change: 1 week: -1.0% (-4.90M) over 7d | 1 month: -1.6% (-7.92M) over 30d | 3 months: +51.4% (165.92M) over 90d
Shares outstanding: 16.07M | fund size: 488.88M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard FTSE Europe ETF (VGK)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48f6035447792dbd5e2b679a673&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fVGK%2flatest-news%2f&c=15844374090970921303&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [Eurozone Flash PMI Slips To 6-Month Low In December As Higher Interest Rates Take A Growing Toll](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48f6035447792dbd5e2b679a673&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978526-eurozone-flash-pmi-slips-to-6-month-low-in-december-as-higher-interest-rates-take-growing-toll&c=16606398771477221394&mkt=en-us)  
  <sub>Seeking Alpha, 16h ago</sub>  
  A combination of slowing economic growth and cooling inflation signalled by December’s flash PMI survey will temper expectations of further interest rate hikes in the eurozone.
- [欧洲ETF-Vanguard MSCI收跌0.34%，成交额2.82亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f48f6035447792dbd5e2b679a673&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszv1579248.shtml&c=12558365351503787353&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，欧洲ETF-Vanguard MSCI（VGK）收跌0.34%，报82.25美元，成交额2.82亿美元，市值284.48亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 82.44 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 84.86 (-2.8%), 50d 86.43 (-4.6%), 200d 87.55 (-5.8%); 50d below 200d
Momentum: RSI(14) 33.6 | MACD -1.077 vs signal -0.723 (histogram -0.354)
Returns: 1d +0.2% | 5d -2.0% | 1m -5.2% | 3m -6.5%
52-week range: 79.18 - 93.19 (now 23.3% of the way up)
Volatility: ATR(14) 1.04 (1.3% of price) | annualised 20d 19.2%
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
Three-year record: +12.6% a year | beta to the market 0.85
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
Weighted price target: +27.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 282.09M | fund size: 23.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Is Northern Trust Morningstar Emerging Markets Factor Tilt ETF (TLTE) a Strong ETF Right Now?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4923cf14271a94a89287b35dfe4&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fis-northern-trust-morningstar-emerging-markets-factor-tilt-etf-tlte-a-strong-etf-right-now-2612%2f&c=15190223942687363956&mkt=en-us)  
  <sub>ainvest, 10h ago</sub>  
  The Northern Trust NTRS+0.14% Morningstar Emerging Markets Factor Tilt ETF (TLTE) made its debut on 09/25/2012, and is a smart beta exchange traded fund that provides broad exposure to the Broad ...
- [新兴市场ETF-Vanguard MSCI收涨1.41%，成交额9.34亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4923cf14271a94a89287b35dfe4&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkektaa0974308.shtml&c=3671681202184002691&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，新兴市场ETF-Vanguard MSCI（VWO）收涨1.41%，报52.6美元，成交额9.34亿美元，市值1118.13亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.29 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 53.44 (-0.3%), 50d 55.53 (-4.0%), 200d 57.85 (-7.9%); 50d below 200d
Momentum: RSI(14) 45.8 | MACD -0.773 vs signal -0.772 (histogram -0.001)
Returns: 1d +1.3% | 5d +1.1% | 1m -1.9% | 3m -11.2%
52-week range: 50.62 - 61.44 (now 24.7% of the way up)
Volatility: ATR(14) 0.94 (1.8% of price) | annualised 20d 33.4%
Volume: 0.03x the 20-day average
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
Three-year record: +11.2% a year | beta to the market 0.77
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
Weighted price target: +66.0% above the current prices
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
Shares outstanding: 1.42B | fund size: 75.58B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Argentina ETF (ARGT)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5186843465a8a686f575086a6fa&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fARGT%2fnews%2f&c=12213296638074623026&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 70.06 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 68.71 (+2.0%), 50d 75.94 (-7.7%), 200d 88.14 (-20.5%); 50d below 200d
Momentum: RSI(14) 45.4 | MACD -1.573 vs signal -2.231 (histogram 0.659)
Returns: 1d +0.8% | 5d +2.7% | 1m -1.0% | 3m -24.2%
52-week range: 64.56 - 102.94 (now 14.3% of the way up)
Volatility: ATR(14) 1.80 (2.6% of price) | annualised 20d 31.1%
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
Three-year record: +11.8% a year | beta to the market 0.13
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
Weighted price target: +64.9% above the current prices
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
Share count change: 1 week: -1.3% (-6.70M) over 7d | 1 month: -10.2% (-60.18M) over 30d | 3 months: -11.7% (-70.37M) over 90d
Shares outstanding: 7.55M | fund size: 528.84M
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
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 111.49 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 109.50 (+1.8%), 50d 113.53 (-1.8%), 200d 121.48 (-8.2%); 50d below 200d
Momentum: RSI(14) 50.2 | MACD -0.446 vs signal -0.762 (histogram 0.316)
Returns: 1d +0.9% | 5d +2.0% | 1m +1.7% | 3m -10.6%
52-week range: 101.51 - 137.69 (now 27.6% of the way up)
Volatility: ATR(14) 2.49 (2.2% of price) | annualised 20d 37.3%
Volume: 0.21x the 20-day average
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
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.6% above the current prices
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
Shares outstanding: 2.55M | fund size: 284.29M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming EIS)

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Poland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f516625e4f499bac61bd6aa63a82&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-poland-etf-us46429b6065&c=14039527490846282493&mkt=en-us)  
  <sub>Business Insider, 30h ago</sub>  
  Latest quote: 37.69-0.72 (-1.88%) No data available Try again later Snapshot Updated Dec 16, 2026 11:23:35 AM ET Historical Prices No data available Try again later ...
- [iShares MSCI Poland ETF (EPOL)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f516625e4f499bac61bd6aa63a82&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEPOL%2fnews%2f&c=12159709946508865067&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.53 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 40.59 (-5.1%), 50d 42.52 (-9.4%), 200d 41.06 (-6.2%); 50d above 200d
Momentum: RSI(14) 34.1 | MACD -1.124 vs signal -0.866 (histogram -0.258)
Returns: 1d +1.4% | 5d -2.1% | 1m -10.7% | 3m -13.2%
52-week range: 34.27 - 45.76 (now 37.1% of the way up)
Volatility: ATR(14) 0.82 (2.1% of price) | annualised 20d 35.5%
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
Three-year record: +25.7% a year | beta to the market 0.89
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
Weighted price target: +16.2% above the current prices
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
Share count change: 1 week: +6.4% (75.75M) over 7d | 1 month: +40.6% (365.57M) over 30d | 3 months: +73.8% (537.28M) over 90d
Shares outstanding: 32.84M | fund size: 1.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Australia ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f500d91e47adaa2d22215072c91b&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-australia-etf-us4642861037&c=14460139732865322138&mkt=en-us)  
  <sub>Business Insider, 9h ago</sub>  
  Latest quote: 25.76 +0.16 (+0.64%) No data available Try again later Snapshot Updated Dec 17, 2026 09:30:01 AM ET Historical Prices No data available Try again later ...
- [澳大利亚ETF-iShares MSCI收跌1.35%，成交额1.69亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f500d91e47adaa2d22215072c91b&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkektaa1020811.shtml&c=14464458799127040333&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，澳大利亚ETF-iShares MSCI（EWA）收跌1.35%，报25.6美元，成交额1.69亿美元，市值11.26亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [澳大利亚ETF-iShares MSCI开盘下跌1.66%，报25.52美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f500d91e47adaa2d22215072c91b&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-16%2fdetail-inkekaee6794646.d.html%3fvt%3d4&c=10338425964390775701&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  澳大利亚ETF-iShares MSCI（EWA）周三美股开盘下跌1.66%，报25.52美元。澳大利亚ETF-iShares MSCI当前市值约为11.21亿美元。此前一个交易日，澳大利亚ETF-iShares MSCI收盘下跌3.06%，报25.95美元。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.78 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 27.53 (-6.3%), 50d 28.43 (-9.3%), 200d 28.83 (-10.6%); 50d below 200d
Momentum: RSI(14) 26.8 | MACD -0.626 vs signal -0.369 (histogram -0.257)
Returns: 1d +0.7% | 5d -6.5% | 1m -8.5% | 3m -10.3%
52-week range: 25.58 - 30.43 (now 4.1% of the way up)
Volatility: ATR(14) 0.44 (1.7% of price) | annualised 20d 24.0%
Volume: 0.03x the 20-day average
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
Ratings by weight: buy 30.6% | hold 25.3% | sell 44.1% (mean 3.43 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -1.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 63.60M | fund size: 1.64B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Canada ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4fe9d194213b461fc7152d1cedc&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-canada-etf-us4642865095&c=5831857821723746335&mkt=en-us)  
  <sub>Business Insider, 9h ago</sub>  
  Latest quote: 55.44 0.00 (0.00%) No data available Try again later Snapshot Updated Dec 17, 2026 08:30:01 AM ET Historical Prices No data available Try again later ...
- [How Much Does iShares MSCI Canada ETF (NYSEARCA:EWC) Cost, and What Does It Hold?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4fe9d194213b461fc7152d1cedc&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2fhow-much-does-ishares-msci-canada-etf-nysearcaewc-cost-and-what-does-it-hold&c=2315019452063765771&mkt=en-us)  
  <sub>kalkine, 31h ago</sub>  
  Shares MSCI Canada ETF (NYSEARCA:EWC) is a US-listed exchange-traded fund from BlackRock's iShares range that trades on NYSE Arca. The fund seeks to track the MSCI Canada Custom Capped Index, which ...
- [Why The Bank Of Canada May Hold Rates In 2027 Even As Inflation Cools](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4fe9d194213b461fc7152d1cedc&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978358-why-bank-canada-may-hold-rates-2027-even-as-inflation-cools&c=13552527474303874245&mkt=en-us)  
  <sub>Seeking Alpha, 29h ago</sub>  
  Canada’s latest consumer price data show inflation easing, but that doesn’t mean the Bank of Canada will cut rates in 2027.
- [加拿大ETF-iShares MSCI收跌0.34%，成交额1.35亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4fe9d194213b461fc7152d1cedc&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszw6592447.shtml&c=45352057028880570&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，加拿大ETF-iShares MSCI（EWC）收跌0.34%，报55.44美元，成交额1.35亿美元，市值74.18亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.69 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 57.17 (-2.6%), 50d 59.00 (-5.6%), 200d 58.67 (-5.1%); 50d above 200d
Momentum: RSI(14) 35.3 | MACD -0.811 vs signal -0.608 (histogram -0.203)
Returns: 1d +0.4% | 5d -2.5% | 1m -5.1% | 3m -7.5%
52-week range: 52.81 - 62.64 (now 29.2% of the way up)
Volatility: ATR(14) 0.84 (1.5% of price) | annualised 20d 21.1%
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
Ratings by weight: buy 87.0% | hold 13.0% | sell 0.0% (mean 2.15 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 94.80M | fund size: 5.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Sweden (EWD) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Sweden Sees 2.2% Inflation. The Number That Matters Is 2.5%.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4fc4f124082ba212889b837bb0a&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fsweden-sees-2-point-2-percent-inflation-the-number-that-matters-is-2-point-5-percent-2612%2f&c=15281402998520916876&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  The Riksbank raised its forecast and cut its rate path. The krona is paying.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 48.15 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 50.31 (-4.3%), 50d 51.12 (-5.8%), 200d 51.21 (-6.0%); 50d below 200d
Momentum: RSI(14) 31.4 | MACD -0.716 vs signal -0.371 (histogram -0.345)
Returns: 1d -0.1% | 5d -4.1% | 1m -6.1% | 3m -5.7%
52-week range: 46.79 - 54.72 (now 17.1% of the way up)
Volatility: ATR(14) 0.75 (1.6% of price) | annualised 20d 24.1%
Volume: 0.04x the 20-day average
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
Three-year record: +10.9% a year | beta to the market 1.10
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
Weighted price target: +10.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 7.65M | fund size: 368.31M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [德国ETF-iShares MSCI开盘下跌0.41%，报38.68美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4f23db84964bad17097406167fb&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-16%2fdetail-inkekaek1150004.d.html%3fvt%3d4&c=9845651656531350383&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  德国ETF-iShares MSCI（EWG）周三美股开盘下跌0.41%，报38.68美元。德国ETF-iShares MSCI当前市值约为18.56亿美元。此前一个交易日，德国ETF-iShares MSCI收盘下跌0.87%，报38.84美元。过去5个交易 ...
- [德国ETF-iShares MSCI收跌0.36%，成交额4208.59万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4f23db84964bad17097406167fb&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-17%2fdetail-inkekszv1610646.d.html%3fvt%3d4&c=13507211467761608354&mkt=en-us)  
  <sub>新浪财经, 15h ago</sub>  
  12月17日，德国ETF-iShares MSCI（EWG）收跌0.36%，报38.7美元，成交额4208.59万美元，市值18.58亿美元。行情数据• 开盘价：38.85美元• 最高价：38.85美元• 最低价：38.35美元• 成交量：109.06万股• ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.85 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 39.98 (-2.8%), 50d 41.09 (-5.5%), 200d 41.80 (-7.1%); 50d below 200d
Momentum: RSI(14) 33.4 | MACD -0.652 vs signal -0.504 (histogram -0.147)
Returns: 1d +0.4% | 5d -1.8% | 1m -6.8% | 3m -7.8%
52-week range: 38.08 - 44.59 (now 11.8% of the way up)
Volatility: ATR(14) 0.56 (1.4% of price) | annualised 20d 20.5%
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
Three-year record: +12.1% a year | beta to the market 0.90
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
Weighted price target: +23.8% above the current prices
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
Shares outstanding: 79.50M | fund size: 3.09B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Italy ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4f8cd0648328dcd54303a3c78b4&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fewi&c=10563642463261866545&mkt=en-us)  
  <sub>Barron's, 30h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [意大利ETF-iShares MSCI收跌0.77%，成交额1701.28万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4f8cd0648328dcd54303a3c78b4&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkektaa1021280.shtml&c=17397031471072980860&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，意大利ETF-iShares MSCI（EWI）收跌0.77%，报52.5美元，成交额1701.28万美元，市值10.95亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.95 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 54.95 (-3.6%), 50d 56.00 (-5.4%), 200d 58.14 (-8.9%); 50d below 200d
Momentum: RSI(14) 36.1 | MACD -0.880 vs signal -0.599 (histogram -0.280)
Returns: 1d +0.9% | 5d -3.4% | 1m -7.1% | 3m -11.8%
52-week range: 50.70 - 63.35 (now 17.8% of the way up)
Volatility: ATR(14) 0.88 (1.7% of price) | annualised 20d 23.5%
Volume: 0.06x the 20-day average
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
Three-year record: +21.0% a year | beta to the market 0.89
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
Weighted price target: +22.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 8.55M | fund size: 452.72M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Japan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ec3bd944ba82fab831aedc21db&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-japan-etf-us46434g8226&c=13681968954991906737&mkt=en-us)  
  <sub>Insider, 25h ago</sub>  
  Live iShares MSCI Japan ETF price, chart, historical prices and fund holdings from Markets Insider.
- [日本ETF-iShares MSCI收涨0.49%，成交额3.16亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ec3bd944ba82fab831aedc21db&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszw6586438.shtml&c=3944068032757835897&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，日本ETF-iShares MSCI（EWJ）收涨0.49%，报85.42美元，成交额3.16亿美元，市值215.64亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 87.22 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 88.13 (-1.0%), 50d 91.31 (-4.5%), 200d 91.85 (-5.0%); 50d below 200d
Momentum: RSI(14) 43.9 | MACD -1.281 vs signal -1.103 (histogram -0.178)
Returns: 1d +2.1% | 5d +0.1% | 1m -1.7% | 3m -10.1%
52-week range: 79.74 - 99.32 (now 38.2% of the way up)
Volatility: ATR(14) 1.57 (1.8% of price) | annualised 20d 29.6%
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
Three-year record: +13.8% a year | beta to the market 0.88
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
Weighted price target: +22.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 227.85M | fund size: 19.87B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Switzerland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4f512e64f0692ef706ba5f8c4dd&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-switzerland-etf-us4642867497&c=8741580649413279556&mkt=en-us)  
  <sub>Insider, 29h ago</sub>  
  Live iShares MSCI Switzerland ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.23 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 62.62 (-3.8%), 50d 63.05 (-4.5%), 200d 61.91 (-2.7%); 50d above 200d
Momentum: RSI(14) 31.5 | MACD -0.765 vs signal -0.374 (histogram -0.392)
Returns: 1d -0.3% | 5d -1.8% | 1m -5.8% | 3m +0.3%
52-week range: 56.31 - 66.56 (now 38.2% of the way up)
Volatility: ATR(14) 0.72 (1.2% of price) | annualised 20d 17.0%
Volume: 0.04x the 20-day average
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
Weighted price target: +6.1% above the current prices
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
Shares outstanding: 28.62M | fund size: 1.72B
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
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.26 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 60.40 (-0.2%), 50d 63.02 (-4.4%), 200d 64.99 (-7.3%); 50d below 200d
Momentum: RSI(14) 44.5 | MACD -1.011 vs signal -1.036 (histogram 0.025)
Returns: 1d +1.5% | 5d +1.8% | 1m -3.1% | 3m -10.1%
52-week range: 55.33 - 71.61 (now 30.3% of the way up)
Volatility: ATR(14) 1.02 (1.7% of price) | annualised 20d 29.0%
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
Three-year record: +12.9% a year | beta to the market 1.11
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
Weighted price target: +49.1% above the current prices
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
Shares outstanding: 5.55M | fund size: 334.44M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWN)

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [西班牙ETF-iShares MSCI开盘下跌1.04%，报53.28美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4fa0c454db8a054b58a7a345026&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-16%2fdetail-inkekaeq1004247.d.html%3fvt%3d4&c=14076295224379595450&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  西班牙ETF-iShares MSCI（EWP）周三美股开盘下跌1.04%，报53.28美元。西班牙ETF-iShares MSCI当前市值约为17.86亿美元。此前一个交易日，西班牙ETF-iShares MSCI收盘下跌2.16%，报53.84美元。过去5 ...
- [西班牙ETF-iShares MSCI收跌0.65%，成交额3887.72万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4fa0c454db8a054b58a7a345026&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-17%2fdetail-inkektai7417530.d.html%3fvt%3d4&c=5851053126687783046&mkt=en-us)  
  <sub>新浪财经, 9h ago</sub>  
  12月17日，西班牙ETF-iShares MSCI（EWP）收跌0.65%，报53.49美元，成交额3887.72万美元，市值17.93亿美元。行情数据• 开盘价：53.18美元• 最高价：53.58美元• 最低价：53.01美元• 成交量：72.83万股• ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.61 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 56.24 (-4.7%), 50d 57.40 (-6.6%), 200d 58.15 (-7.8%); 50d below 200d
Momentum: RSI(14) 30.4 | MACD -1.023 vs signal -0.657 (histogram -0.365)
Returns: 1d +0.2% | 5d -3.7% | 1m -8.3% | 3m -11.5%
52-week range: 51.63 - 63.23 (now 17.1% of the way up)
Volatility: ATR(14) 0.87 (1.6% of price) | annualised 20d 21.2%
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
Three-year record: +25.4% a year | beta to the market 0.80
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
Weighted price target: +16.9% above the current prices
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
Shares outstanding: 37.35M | fund size: 2.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [India ETF ranks third globally in November as Taiwan, chip funds slide](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f509da7c4accbf62ac5fe1a7611e&url=https%3a%2f%2fwww.thehindubusinessline.com%2fmarkets%2findia-etf-ranks-third-globally-in-november-as-taiwan-chip-funds-slide%2farticle71826812.ece&c=17554275320697172870&mkt=en-us)  
  <sub>The Hindu BusinessLine, 17h ago</sub>  
  India returned 12% over three months and 8% over six months but is down 2% year-to-date and flat over one year ...
- [How Is iShares MSCI Taiwan ETF (NYSEARCA:EWT) Positioned Across Taiwanese Stocks?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f509da7c4accbf62ac5fe1a7611e&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2fhow-is-ishares-msci-taiwan-etf-nysearcaewt-positioned-across-taiwanese-stocks&c=6944411196210663388&mkt=en-us)  
  <sub>kalkine, 31h ago</sub>  
  Shares MSCI Taiwan ETF (NYSEARCA:EWT) is a US-listed exchange-traded fund from BlackRock's iShares range that trades on NYSE Arca. The fund seeks to track the MSCI Taiwan 25/50 Index, which covers ...
- [iShares MSCI Taiwan ETF (EWT)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f509da7c4accbf62ac5fe1a7611e&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWT%2fnews%2f&c=8807826098330365269&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [Taiwan Hikes Rates For The First Time Since 2023](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f509da7c4accbf62ac5fe1a7611e&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978589-taiwan-hikes-rates-first-time-since-2023&c=17784903107306898820&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  Taiwan's Central Bank of China finally delivered a 12.5bp rate hike to 2.125% amid rising inflation and strong economic growth.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 78.64 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 84.57 (-7.0%), 50d 95.18 (-17.4%), 200d 96.16 (-18.2%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -4.827 vs signal -4.120 (histogram -0.708)
Returns: 1d +4.4% | 5d -5.5% | 1m -11.3% | 3m -29.6%
52-week range: 60.03 - 118.00 (now 32.1% of the way up)
Volatility: ATR(14) 4.61 (5.9% of price) | annualised 20d 105.9%
Volume: 0.16x the 20-day average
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
Three-year record: +20.4% a year | beta to the market 1.42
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
Weighted price target: +66.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 85.00M | fund size: 6.68B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Bank of England ditches expected December interest rate hike](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4f13f214071bff6b7a593f91664&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683753-bank-of-england-ditches-rate-hike-holds-interest-rates-at-4&c=14855876443950589645&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  The Bank of England kept its benchmark interest rate unchanged at 4% on Thursday, with the Monetary Policy Committee voting 5-4 to hold after raising rates in November.
- [U.K. Flash PMI Signals Sharply Slower Growth And Weaker Inflation In December](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4f13f214071bff6b7a593f91664&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978523-uk-flash-pmi-signals-sharply-slower-growth-weaker-inflation-in-december&c=11212898036796585130&mkt=en-us)  
  <sub>Seeking Alpha, 16h ago</sub>  
  Businesses reported a worryingly sharp slowing of output growth amid a deterioration of order books in December.
- [英国ETF-iShares MSCI收跌1.07%，成交额1.47亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4f13f214071bff6b7a593f91664&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkektai7407923.shtml&c=1498078465965610578&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，英国ETF-iShares MSCI（EWU）收跌1.07%，报44.24美元，成交额1.47亿美元，市值36.19亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 44.21 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 46.31 (-4.5%), 50d 47.01 (-6.0%), 200d 46.97 (-5.9%); 50d above 200d
Momentum: RSI(14) 31.0 | MACD -0.554 vs signal -0.237 (histogram -0.317)
Returns: 1d -0.1% | 5d -5.3% | 1m -5.8% | 3m -6.5%
52-week range: 42.94 - 49.39 (now 19.7% of the way up)
Volatility: ATR(14) 0.63 (1.4% of price) | annualised 20d 20.2%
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
Weighted price target: +23.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 67.80M | fund size: 3.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Mexico ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f50d0458416d856adfc9a77ab725&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2feww&c=16494022228612693454&mkt=en-us)  
  <sub>Barron's, 30h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [iShares MSCI Mexico ETF (EWW)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f50d0458416d856adfc9a77ab725&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWW%2flatest-news%2f&c=11875460064645588513&mkt=en-us)  
  <sub>Yahoo Finance, 24h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [墨西哥投资指数ETF-iShares MSCI收跌1.27%，成交额7137.78万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f50d0458416d856adfc9a77ab725&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszv1616381.shtml&c=12294679698383276674&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，墨西哥投资指数ETF-iShares MSCI（EWW）收跌1.27%，报67.05美元，成交额7137.78万美元，市值13.48亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [墨西哥投资指数ETF-iShares MSCI开盘上涨0.24%，报68.08美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f50d0458416d856adfc9a77ab725&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-16%2fdetail-inkekaee6794256.d.html%3fvt%3d4&c=5999265738722416175&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  墨西哥投资指数ETF-iShares MSCI（EWW）周三美股开盘上涨0.24%，报68.08美元。墨西哥投资指数ETF-iShares MSCI当前市值约为13.62亿美元。此前一个交易日，墨西哥投资指数ETF-iShares MSCI收盘下跌2.43%， ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 67.43 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 71.61 (-5.8%), 50d 73.76 (-8.6%), 200d 75.37 (-10.5%); 50d below 200d
Momentum: RSI(14) 28.4 | MACD -1.738 vs signal -1.174 (histogram -0.564)
Returns: 1d +0.6% | 5d -3.7% | 1m -12.2% | 3m -8.1%
52-week range: 67.05 - 81.23 (now 2.7% of the way up)
Volatility: ATR(14) 1.38 (2.0% of price) | annualised 20d 21.4%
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
Three-year record: +4.3% a year | beta to the market 0.86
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
Weighted price target: +22.1% above the current prices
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
Shares outstanding: 18.90M | fund size: 1.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The Kospi is down 44%, and South Korea’s president is pitching it on CNBC](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5066f134a01823411fb640d998a&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fthe-kospi-is-down-44-and-south-korea-s-president-is-pitching-it-on-cnbc%2far-AA2jvOUK&c=1678247411517258503&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 26h ago</sub>  
  Quick ReadSouth Korea's president says "now may be the cheapest time to buy" stocks, yet EWY's forward P/E of 4 signals the market expects earnings to fall.SK Hynix and Samsung make up about 42% of ...
- [KOSPI Reclaims 5,150 on Institutional Buying as Foreigners, Retail Sell](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5066f134a01823411fb640d998a&url=https%3a%2f%2fen.sedaily.com%2fmarket%2f2026%2f12%2f17%2fkospi-reclaims-5150-on-institutional-buying-as-foreigners&c=14205200755300217919&mkt=en-us)  
  <sub>en.sedaily, 21h ago</sub>  
  The KOSPI closed at 5,153.66 on Dec. 17, up 2.26%, as institutions bought a net 836.7 billion won while foreigners and retail investors sold.
- [KOSPI Jumps 3% on US Chip Rally; Ninth Straight Day of Foreign Selling Remains a Wild Card](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5066f134a01823411fb640d998a&url=https%3a%2f%2ffinance.biggo.com%2fnews%2fa0ee1105-0f25-4a6e-8200-0af85d2e5b6b&c=12625733129459360268&mkt=en-us)  
  <sub>finance.biggo, 23h ago</sub>  
  Following a 5.99% surge in the Philadelphia Semiconductor Index on Wall Street overnight, South Korea's KOSPI opened 3.03% higher at 5,192.30 on ...
- [iShares MSCI South Korea ETF (EWY) stock forecast and price target](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5066f134a01823411fb640d998a&url=https%3a%2f%2ffinance.yahoo.com%2fresearch%2fstock-forecast%2fEWY%2f&c=9792963767035984353&mkt=en-us)  
  <sub>Yahoo Finance, 23h ago</sub>  
  Find the latest iShares MSCI South Korea ETF EWY analyst stock forecast, price target, and recommendation trends with in-depth analysis from research reports.
- [EWY가 뭐길래…한국 증시·환율 흔드나](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5066f134a01823411fb640d998a&url=https%3a%2f%2fwww.msn.com%2fko-kr%2fmoney%2f%25EA%25B2%25BD%25EC%25A0%259C%2fewy%25EA%25B0%2580-%25EB%25AD%2590%25EA%25B8%25B8%25EB%259E%2598-%25ED%2595%259C%25EA%25B5%25AD-%25EC%25A6%259D%25EC%258B%259C-%25ED%2599%2598%25EC%259C%25A8-%25ED%259D%2594%25EB%2593%259C%25EB%2582%2598%2far-AA2jJHMP&c=14392279338411769153&mkt=en-us)  
  <sub>시대신문 on MSN, 16h ago</sub>  
  미국 증시에 상장된 한국 주식 상장지수펀드(ETF) 하나가 국내 증시와 외환시장을 흔들고 있다. 증권가에선 블랙록의 '아이셰어즈 MSCI 사우스코리아 ETF(EWY)'가 3조원대 연말 분배금을 마련하는 과정에서 외국인 매도와 원/달러 환율 상승을 자극했다고 본다.17일 서울 외환시장에 따르면 이날 원/달러 환율은 전 거래일 주간 종가(1350.0원)보다 7 ...
- [[Forex Close] KOSPI Recovery and Exporter Demand Drive Dollar-Won Rate Down to 1,340 Level](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5066f134a01823411fb640d998a&url=https%3a%2f%2fen.infomaxai.com%2fnews%2farticleView.html%3fidxno%3d153613&c=7492763438539281033&mkt=en-us)  
  <sub>en.infomaxai, 17h ago</sub>  
  (Seoul=Yonhap Infomax) Yoon Woo Shin - The dollar-won exchange rate halted its two-day surge and fell to the 1,340 level amid a rebound in the KOSPI index. The decline was further driven by the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 124.35 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 138.41 (-10.2%), 50d 146.74 (-15.3%), 200d 164.56 (-24.4%); 50d below 200d
Momentum: RSI(14) 38.4 | MACD -4.843 vs signal -3.027 (histogram -1.817)
Returns: 1d +0.7% | 5d -13.0% | 1m -8.1% | 3m -31.4%
52-week range: 88.58 - 219.20 (now 27.4% of the way up)
Volatility: ATR(14) 6.93 (5.6% of price) | annualised 20d 87.8%
Volume: 0.25x the 20-day average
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
Three-year record: +31.5% a year | beta to the market 2.70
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 75.60M | fund size: 9.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Brazil's Inflation Is Heading Past 6%. The Debt Is Why Rate Cuts Keep Slipping](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f50b6d804a55b0e42bb9427c897d&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fbrazils-inflation-is-heading-past-6-percent-the-debt-is-why-rate-cuts-keep-slipping-2612%2f&c=13466202954087559578&mkt=en-us)  
  <sub>ainvest, 9h ago</sub>  
  The debt ratio shows the result. Brazil's gross general government debt, the broadest measure, reached 83.7% of GDP in October, up from 82.9% in September. The Finance Ministry's Prisma Fiscal survey, ...
- [Após quatro quedas seguidas, Ibovespa hoje acompanha índices de NY e sobe](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f50b6d804a55b0e42bb9427c897d&url=https%3a%2f%2fwww.msn.com%2fpt-br%2fdinheiro%2fprincipais-a%25C3%25A7%25C3%25B5es%2fap%25C3%25B3s-quatro-quedas-seguidas-ibovespa-hoje-acompanha-%25C3%25ADndices-de-ny-e-sobe%2far-AA2jF60J&c=11799367742456150525&mkt=en-us)  
  <sub>Estadão on MSN, 29h ago</sub>  
  Em dia de agenda esvaziada no Brasil, investidores repercutem dados de vendas no varejo dos Estados Unidos ...
- [巴西ETF-iShares MSCI收涨0.24%，成交额6.38亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f50b6d804a55b0e42bb9427c897d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszv1589721.shtml&c=7421103820828458578&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，巴西ETF-iShares MSCI（EWZ）收涨0.24%，报28.78美元，成交额6.38亿美元，市值75.1亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [RPM e decisões de juro na Europa dão o tom dos negócios; Ibovespa em dólar sobe nesta quinta-feira (17)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f50b6d804a55b0e42bb9427c897d&url=https%3a%2f%2fwww.moneytimes.com.br%2frpm-e-decisoes-de-juro-na-europa-dao-o-tom-dos-negocios-ibovespa-em-dolar-sobe-nesta-quinta-feira-17-jcav%2f&c=16605975948726062827&mkt=en-us)  
  <sub>Money Times, 15h ago</sub>  
  O rumo das taxas de juros no Brasil e no exterior dita o caminho dos ativos financeiros nesta quinta-feira (17). O Relatório de Política Monetária (RPM) ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.02 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 30.50 (-4.8%), 50d 34.02 (-14.7%), 200d 36.13 (-19.7%); 50d below 200d
Momentum: RSI(14) 35.7 | MACD -1.088 vs signal -1.036 (histogram -0.052)
Returns: 1d +0.9% | 5d -3.8% | 1m -6.4% | 3m -22.6%
52-week range: 28.54 - 43.54 (now 3.2% of the way up)
Volatility: ATR(14) 0.88 (3.0% of price) | annualised 20d 47.4%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.87 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +37.5% above the current prices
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
Shares outstanding: 200.55M | fund size: 5.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI South Africa ETF (EZA)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5130dde4a438cf22483152a5aa5&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEZA%2fnews%2f&c=9164443341393012271&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.42 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 59.89 (-2.4%), 50d 62.62 (-6.7%), 200d 66.21 (-11.8%); 50d below 200d
Momentum: RSI(14) 39.1 | MACD -1.052 vs signal -0.921 (histogram -0.131)
Returns: 1d +0.0% | 5d -2.2% | 1m -7.3% | 3m -14.7%
52-week range: 56.26 - 81.60 (now 8.5% of the way up)
Volatility: ATR(14) 1.39 (2.4% of price) | annualised 20d 35.7%
Volume: 0.04x the 20-day average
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
Three-year record: +18.4% a year | beta to the market 1.15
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
Weighted price target: +32.7% above the current prices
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
Shares outstanding: 7.90M | fund size: 461.54M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [What Does the VanEck Gold Miners ETF (ASX:GDX) Distribution Yield Mean for Income Holders?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4eadd5a4220a82dde0f8a4fc07e&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmining%2fwhat-does-the-vaneck-gold-miners-etf-asxgdx-distribution-yield-mean-for-income-holders&c=12549904595465867371&mkt=en-us)  
  <sub>kalkine, 14h ago</sub>  
  The VanEck Gold Miners ETF (ASX:GDX) is an exchange traded fund that invests in a basket of listed gold Mining companies from around the world. Units in ASX:GDX closed at A$103.94 in today's session, ...
- [Gold bears aren’t out of the woods yet, but BTIG sees a bullish setup for gold, silver ETFs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4eadd5a4220a82dde0f8a4fc07e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fgold-bears-aren-t-out-of-the-woods-yet-but-btig-sees-a-bullish-setup-for-gold-silver-etfs%2far-AA2jI2cU&c=14131844666168253722&mkt=en-us)  
  <sub>Benzinga on MSN, 30h ago</sub>  
  BTIG strategist Jonathan Krinsky sees further upside for SPDR Gold Shares (NYSE:GLD), iShares Silver Trust (NYSE:SLV) and VanEck Gold Miners ETF (NYSE:GDX), even as the broader precious-metals trend ...
- [Gold slips to two-week low as dollar rallies, yields tick higher](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4eadd5a4220a82dde0f8a4fc07e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fgold-slips-to-two-week-low-as-dollar-rallies-yields-tick-higher%2far-AA2jIhb5&c=9306538234389807756&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 24h ago</sub>  
  Gold futures resumed their recent slide Wednesday after a pause in the previous session, as the dollar rallied to a fresh 21-month high and yields edged up, reinforcing expectations of another ...
- [BTIG's Krinsky Sees Tactical Upside for Gold and Silver ETFs Even as the Bear Trend Holds](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4eadd5a4220a82dde0f8a4fc07e&url=https%3a%2f%2ffinance.biggo.com%2fnews%2f15154b9c-1da5-462d-b5b4-ce2fd21cb042&c=9602440431869041697&mkt=en-us)  
  <sub>finance.biggo, 30h ago</sub>  
  BTIG strategist Jonathan Krinsky sees further tactical upside in gold and silver ETFs even as the primary precious-metals trend stays bearish.
- [VanEck Gold Miners ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4eadd5a4220a82dde0f8a4fc07e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvaneck-gold-miners-etf-us92189f1066&c=3954378611205053520&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live VanEck Gold Miners ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 77.06 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 77.39 (-0.4%), 50d 81.20 (-5.1%), 200d 86.53 (-10.9%); 50d below 200d
Momentum: RSI(14) 45.8 | MACD -0.999 vs signal -0.901 (histogram -0.098)
Returns: 1d +1.7% | 5d -1.8% | 1m -3.2% | 3m -19.3%
52-week range: 68.40 - 115.84 (now 18.3% of the way up)
Volatility: ATR(14) 3.10 (4.0% of price) | annualised 20d 56.4%
Volume: 0.14x the 20-day average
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
Three-year record: +36.8% a year | beta to the market 0.94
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
Weighted price target: +24.2% above the current prices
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
Share count change: 1 week: +6.9% (1.60B) over 7d | 1 month: +10.1% (2.27B) over 30d | 3 months: -0.6% (-145.89M) over 90d
Shares outstanding: 321.38M | fund size: 24.77B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Has Oracle stock finally hit bottom? What the charts tell us.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d7a1224164908150db0002087b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fhas-oracle-stock-finally-hit-bottom-what-the-charts-tell-us%2far-AA2jIcKE&c=7387456497419265488&mkt=en-us)  
  <sub>Barron's on MSN, 28h ago</sub>  
  The worst of Oracle’s stock decline could be behind it.
- [iShares Expanded Tech-Software Sector ETF (IGV)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d7a1224164908150db0002087b&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fIGV%2flatest-news%2f&c=9469697859035409732&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 99.61 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 98.03 (+1.6%), 50d 102.39 (-2.7%), 200d 95.90 (+3.9%); 50d above 200d
Momentum: RSI(14) 50.4 | MACD -0.850 vs signal -1.031 (histogram 0.181)
Returns: 1d +1.7% | 5d +1.9% | 1m +4.0% | 3m -4.5%
52-week range: 74.67 - 112.67 (now 65.6% of the way up)
Volatility: ATR(14) 3.02 (3.0% of price) | annualised 20d 35.2%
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
Three-year record: +6.4% a year | beta to the market 1.15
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
Weighted price target: +24.1% above the current prices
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
Shares outstanding: 12.50M | fund size: 1.25B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [India ETF ranks third globally in November as Taiwan, chip funds slide](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5046f2748d68e650fc0063f1505&url=https%3a%2f%2fwww.thehindubusinessline.com%2fmarkets%2findia-etf-ranks-third-globally-in-november-as-taiwan-chip-funds-slide%2farticle71826812.ece&c=17554275320697172870&mkt=en-us)  
  <sub>The Hindu BusinessLine, 17h ago</sub>  
  India returned 12% over three months and 8% over six months but is down 2% year-to-date and flat over one year ...
- [Gold ETF inflows in India: November flows hit $1 billion, highest since January; should you invest in yellow metal now?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5046f2748d68e650fc0063f1505&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fgold-etf-inflows-in-india-november-flows-hit-1-billion-highest-since-january-should-you-invest-in-yellow-metal-now%2far-AA2jLyiN&c=5481158840236380717&mkt=en-us)  
  <sub>Mint on MSN, 11h ago</sub>  
  Gold ETF inflows in India: Indian gold ETFs attracted nearly $1 billion in November, defying the global trend of investor outflows as domestic buyers used falling prices to add gold to their ...
- [Gold Rate Today In Pune: December 17, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5046f2748d68e650fc0063f1505&url=https%3a%2f%2fwww.forbes.com%2fadvisor%2fin%2finvesting%2fgold%2fgold-rate-in-india%2fpune%2f&c=8497954195489607551&mkt=en-us)  
  <sub>Forbes, 13h ago</sub>  
  The price of gold is different across Indian states and cities. Forbes Advisor has put together the gold price of one and 10 grams of 24-Carat and 22-Carat pure gold in Pune today, as of 9:34 am. Gold ...
- [India Gold Market Update: Price Dip Draws Buyers](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5046f2748d68e650fc0063f1505&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978597-india-gold-market-update-price-dip-draws-buyers&c=13892949930497182194&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  Gold prices declined further in November, with domestic prices falling more sharply than international prices, largely due to rupee appreciation.
- [India's SEBI mandates full insurance for gold ETF vaults](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5046f2748d68e650fc0063f1505&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2findias-sebi-mandates-full-insurance-035118774.html&c=8424558160453483370&mkt=en-us)  
  <sub>Yahoo Finance, 23h ago</sub>  
  Vault managers in India must now carry full insurance on the physical gold and silver that underpins exchange-traded funds and derivatives, and must pay investors back if any of that metal is lost or ...
- [VanEck India Growth Leaders ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f5046f2748d68e650fc0063f1505&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fglin&c=6673481507309444894&mkt=en-us)  
  <sub>Barron's, 22h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.74 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 52.86 (-0.2%), 50d 50.35 (+4.7%), 200d 49.11 (+7.4%); 50d above 200d
Momentum: RSI(14) 56.2 | MACD 0.651 vs signal 0.827 (histogram -0.176)
Returns: 1d -0.1% | 5d +0.5% | 1m +1.6% | 3m +9.8%
52-week range: 45.42 - 54.56 (now 80.0% of the way up)
Volatility: ATR(14) 0.52 (1.0% of price) | annualised 20d 15.0%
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
Three-year record: +3.5% a year | beta to the market 0.45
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
Weighted price target: +15.0% above the current prices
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
Share count change: 1 week: +0.5% (34.79M) over 7d | 1 month: +26.0% (1.56B) over 30d | 3 months: +3.4% (249.70M) over 90d
Shares outstanding: 143.62M | fund size: 7.57B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [ITA - iShares US Aerospace & Defense ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4da49874f0ea0ad4db14ac0bfbf&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fITA%2fpeers%2frelated-funds%2fperformance&c=7415736691576115543&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [How to Buy Anduril Stock in 2026: IPO Status, Valuation, and Investment Alternatives](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4da49874f0ea0ad4db14ac0bfbf&url=https%3a%2f%2fwww.thestockdork.com%2fhow-to-buy-anduril-stock%2f&c=1884396231067162788&mkt=en-us)  
  <sub>The Stock Dork, 23h ago</sub>  
  Learn how to buy Anduril stock in 2026, its IPO status, private share restrictions, company valuation, defense stock alternatives, ETFs, and risks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 70.63 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 71.10 (-0.7%), 50d 70.28 (+0.5%), 200d 74.95 (-5.8%); 50d below 200d
Momentum: RSI(14) 47.6 | MACD 0.340 vs signal 0.543 (histogram -0.203)
Returns: 1d +0.7% | 5d -2.5% | 1m +1.5% | 3m -0.9%
52-week range: 66.17 - 84.41 (now 24.5% of the way up)
Volatility: ATR(14) 1.55 (2.2% of price) | annualised 20d 27.9%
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
Three-year record: +20.5% a year | beta to the market 0.99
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
Weighted price target: +20.8% above the current prices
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
Share count change: 1 week: +1.9% (212.78M) over 7d | 1 month: -3.9% (-473.88M) over 30d | 3 months: +161.2% (7.16B) over 90d
Shares outstanding: 164.30M | fund size: 11.60B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Transportation ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4dc94004756928137e894c278f8&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-transportation-average-etf-us4642871929&c=5213877591395758126&mkt=en-us)  
  <sub>Business Insider, 10h ago</sub>  
  Latest quote: 76.33 0.00 (0.00%) No data available Try again later Snapshot Updated Dec 17, 2026 07:38:01 AM ET Historical Prices No data available Try again later ...
- [运输指数ETF-iShares收跌0.48%，成交额8711.32万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4dc94004756928137e894c278f8&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkektai7417111.shtml&c=8447406949025872133&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，运输指数ETF-iShares（IYT）收跌0.48%，报76.33美元，成交额8711.32万美元，市值18.66亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [运输指数ETF-iShares开盘上涨0.05%，报76.73美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4dc94004756928137e894c278f8&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-16%2fdetail-inkekaec1748962.d.html%3fvt%3d4&c=5083420735774998730&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  运输指数ETF-iShares（IYT）周三美股开盘上涨0.05%，报76.73美元。运输指数ETF-iShares当前市值约为18.73亿美元。此前一个交易日，运输指数ETF-iShares收盘下跌2.38%，报76.70美元。过去5个交易日，运输指数ETF ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.88 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 80.73 (-4.8%), 50d 81.31 (-5.4%), 200d 82.03 (-6.3%); 50d below 200d
Momentum: RSI(14) 36.2 | MACD -1.256 vs signal -0.572 (histogram -0.684)
Returns: 1d +0.7% | 5d -2.2% | 1m -6.6% | 3m -4.2%
52-week range: 72.18 - 90.01 (now 26.4% of the way up)
Volatility: ATR(14) 1.67 (2.2% of price) | annualised 20d 25.8%
Volume: 0.03x the 20-day average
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
Three-year record: +6.3% a year | beta to the market 1.13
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
Weighted price target: +29.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 2.80M | fund size: 215.26M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [JPMorgan says Wells Fargo is the best bank to buy at a tough time for the sector](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ccc9f646a284a44c9a5b5ccc7a&url=https%3a%2f%2fwww.cnbc.com%2f2026%2f12%2f17%2fjpmorgan-says-wells-fargo-is-best-bank-to-buy-as-sector-struggles.html&c=8846116348689029842&mkt=en-us)  
  <sub>CNBC, 10h ago</sub>  
  Wells Fargo is likely to gain ground, even as a combination of macroeconomic and AI-linked concerns continue to weigh on bank stocks, according to JPMorgan.
- [A record 12-day losing streak drags US bank stocks into a bear market](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ccc9f646a284a44c9a5b5ccc7a&url=https%3a%2f%2fwww.wealthprofessional.ca%2finvestments%2fequity-markets%2fa-record-12-day-losing-streak-drags-us-bank-stocks-into-a-bear-market%2f394278&c=18385385140127611146&mkt=en-us)  
  <sub>Wealth Professional, 10h ago</sub>  
  CNBC reported that the SPDR S&P Bank ETF (KBE) has posted a negative return only three times in periods when the State Street SPDR S&P 500 ETF (SPY) gained more than 20 percent over 12 months, since ...
- [US bank sector bear market deepens as KBE falls 13% in 12 sessions](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ccc9f646a284a44c9a5b5ccc7a&url=https%3a%2f%2fen.cryptonomist.ch%2f2026%2f12%2f17%2fus-bank-sector-bear-market%2f&c=2001480308564499370&mkt=en-us)  
  <sub>The Cryptonomist, 10h ago</sub>  
  The US bank sector bear market worsens as yield curve flattening and rising cybersecurity costs challenge bank stocks amid Fed interest hikes.
- [Bank Stocks End Record 12-Day Slide, but the Bear Market Remains](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ccc9f646a284a44c9a5b5ccc7a&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fbank-stocks-end-record-12-003000553.html&c=627125665121035469&mkt=en-us)  
  <sub>Yahoo Finance, 22h ago</sub>  
  Bank stocks ended a record 12-day slide, but a flat yield curve and cyber risk still keep lenders in a bear market.
- [US Bank Stocks Fall for a Record 12 Straight Sessions, Sector Enters Bear Market as Wall Street Bulls Face a Confidence Test](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ccc9f646a284a44c9a5b5ccc7a&url=https%3a%2f%2ffinance.biggo.com%2fnews%2fd98ea23b-f40a-4c1d-8414-0d43375cac15&c=9188334465033379159&mkt=en-us)  
  <sub>finance.biggo, 18h ago</sub>  
  The selloff in US bank stocks is deepening. The SPDR S&P Bank ETF (KBE) fell for a 12th straight session on Tuesday, its longest losing streak ...
- [US Bank Stocks Hit Record 12-Day Losing Streak, Entering Bear Market](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ccc9f646a284a44c9a5b5ccc7a&url=https%3a%2f%2fwww.kucoin.com%2fnews%2fflash%2fus-bank-stocks-hit-record-12-day-losing-streak-entering-bear-market&c=15731727827146291505&mkt=en-us)  
  <sub>kucoin, 10h ago</sub>  
  U.S. bank ETFs have fallen for 12 consecutive trading days, marking the longest such streak since their inception, as the banking sector enters bear market terr ...
- [Banks' Bear Market: Why KBE's Pain Matters for Your Portfolio](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ccc9f646a284a44c9a5b5ccc7a&url=https%3a%2f%2fwww.briefs.co%2fnews%2fbanks-bear-market-why-kbe-s-pain-matters-for-your-portfolio%2f&c=2611094207712261114&mkt=en-us)  
  <sub>briefs, 21h ago</sub>  
  SPDR S&P Bank ETF KBE fell 13% over 12 straight sessions; regional KRE matched the streak as yield-curve flattening and cyber risks pressure banks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.17 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 66.19 (-7.6%), 50d 69.41 (-11.9%), 200d 70.80 (-13.6%); 50d below 200d
Momentum: RSI(14) 23.0 | MACD -2.660 vs signal -2.040 (histogram -0.620)
Returns: 1d +1.0% | 5d -4.0% | 1m -13.7% | 3m -15.9%
52-week range: 60.24 - 77.93 (now 5.3% of the way up)
Volatility: ATR(14) 1.38 (2.3% of price) | annualised 20d 18.5%
Volume: 0.15x the 20-day average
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
Three-year record: +7.2% a year | beta to the market 0.90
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
Weighted price target: +38.2% above the current prices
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
Share count change: 1 week: +8.9% (333.97M) over 7d | 1 month: +21.0% (707.07M) over 30d | 3 months: +23.2% (766.96M) over 90d
Shares outstanding: 66.65M | fund size: 4.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Bupa Arabia Wins Regulatory Nod for New Visitor Insurance Product](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f50f84fc41818ccc11e050d88bb1&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fbupa-arabia-wins-regulatory-nod-for-new-visitor-insurance-product-ce7850dddb8bf627&c=16197802053396167869&mkt=en-us)  
  <sub>MarketScreener, 8h ago</sub>  
  Bupa Arabia for Cooperative Insurance Company SJSC is a Saudi Arabia-based Insurance company, which underwrites medical insurance. The Company provides cooperative insurance opera ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.86 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 35.01 (-3.3%), 50d 35.07 (-3.4%), 200d 37.37 (-9.4%); 50d below 200d
Momentum: RSI(14) 33.1 | MACD -0.348 vs signal -0.146 (histogram -0.203)
Returns: 1d +1.1% | 5d -3.6% | 1m -5.7% | 3m -9.5%
52-week range: 33.48 - 40.63 (now 5.3% of the way up)
Volatility: ATR(14) 0.36 (1.1% of price) | annualised 20d 15.5%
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
Share count change: 1 week: +4.8% (25.36M) over 7d | 1 month: +6.5% (33.80M) over 30d | 3 months: -2.4% (-13.88M) over 90d
Shares outstanding: 16.44M | fund size: 556.69M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Hawkishness on China is here to stay, says Rockefeller Capital's Ruchir Sharma](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f502504e44fbb5b8715549b259d1&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fhawkishness-on-china-is-here-to-stay-says-rockefeller-capital-s-ruchir-sharma%2far-AA2jHdfy&c=6015151240667145025&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 31h ago</sub>  
  Rockefeller International Chairman Ruchir Sharma says that while the Trump-Xi dinner at the G20 in Florida appeared "slightly dovish" on the surface, bipartisan hawkishness toward China in Washington ...
- [iShares MSCI China ETF (MCHI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f502504e44fbb5b8715549b259d1&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fMCHI%2fseasonality%2f&c=8850008774580383959&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.13 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 46.91 (-1.7%), 50d 48.96 (-5.8%), 200d 53.58 (-13.9%); 50d below 200d
Momentum: RSI(14) 38.1 | MACD -0.801 vs signal -0.804 (histogram 0.004)
Returns: 1d +0.5% | 5d -1.1% | 1m -4.7% | 3m -13.1%
52-week range: 45.88 - 64.26 (now 1.4% of the way up)
Volatility: ATR(14) 0.67 (1.5% of price) | annualised 20d 22.4%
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
Weighted price target: +68.3% above the current prices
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
Share count change: 1 week: +3.0% (160.75M) over 7d | 1 month: +6.5% (330.19M) over 30d | 3 months: -0.2% (-10.44M) over 90d
Shares outstanding: 118.12M | fund size: 5.45B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [3 ETFs For Owning SK hynix As Chip Stocks Rebound](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d525ce429e8bc1e50b6d489051&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2f3-etfs-owning-sk-hynix-131110255.html&c=17071082778933579351&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Owning SK hynix directly means you feel every bump from its own issues, including what Simply Wall St flags as a volatile share price in recent months and a high share of earnings that are not paid in ...
- [Michael Burry's Nvidia pivot: Could an AI bear-market rally lift these ETFs?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d525ce429e8bc1e50b6d489051&url=https%3a%2f%2fwww.msn.com%2fen-us%2ftechnology%2ftech-companies%2fmichael-burry-s-nvidia-pivot-could-an-ai-bear-market-rally-lift-these-etfs%2far-AA2jIecS&c=11567995036298203675&mkt=en-us)  
  <sub>Benzinga on MSN, 26h ago</sub>  
  Michael Burry is preparing for a potential rebound in artificial intelligence (AI) stocks, even as he warns that deteriorating fundamentals could prolong the sector’s downturn. His latest Nvidia corp ...
- [India ETF ranks third globally in November as Taiwan, chip funds slide](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d525ce429e8bc1e50b6d489051&url=https%3a%2f%2fwww.thehindubusinessline.com%2fmarkets%2findia-etf-ranks-third-globally-in-november-as-taiwan-chip-funds-slide%2farticle71826812.ece&c=17554275320697172870&mkt=en-us)  
  <sub>The Hindu BusinessLine, 17h ago</sub>  
  India returned 12% over three months and 8% over six months but is down 2% year-to-date and flat over one year ...
- [Citi sees no AI chip slowdown through 2028: Is the selloff in semiconductor ETFs overdone?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d525ce429e8bc1e50b6d489051&url=https%3a%2f%2fwww.msn.com%2fen-us%2ftechnology%2ftech-companies%2fciti-sees-no-ai-chip-slowdown-through-2028-is-the-selloff-in-semiconductor-etfs-overdone%2far-AA2jHY2w&c=5261970250044187643&mkt=en-us)  
  <sub>Benzinga on MSN, 29h ago</sub>  
  The artificial intelligence (AI) trade is facing a difficult contradiction. Concerns about the cost and profitability of AI infrastructure have weighed on semiconductor stocks. At the same time, ...
- [Broadcom Has Dropped 27%, and It’s Hiding in 5 of America’s Most Popular Retirement ETFs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d525ce429e8bc1e50b6d489051&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f16%2fbroadcom-has-dropped-27-and-its-hiding-in-5-of-americas-most-popular-retirement-etfs%2f&c=15834104926522853948&mkt=en-us)  
  <sub>24/7 Wall St., 32h ago</sub>  
  Five ETFs that look like a safe, diversified spread of hundreds of stocks may be quietly stacking the same falling chipmaker in your account. Add up the overlap in a sample $1 million portfolio and ...
- [Retirees Have a 1,400% Micron Problem to Solve Before They’re Safe](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d525ce429e8bc1e50b6d489051&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f17%2fretirees-have-a-1400-micron-problem-to-solve-before-theyre-safe%2f&c=10021543787189944704&mkt=en-us)  
  <sub>24/7 Wall St., 13h ago</sub>  
  A memory-chip maker with a history of brutal busts now sits inside the fund many retirees own on autopilot. One hypothetical $10,000 bet shows how quietly a single cyclical stock can take over a nest ...
- [S&P 500, Nasdaq Futures Gain Amid Uptick In Chipmaker Stocks — META, ANT, NVDA, AVGO In Focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d525ce429e8bc1e50b6d489051&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fs-and-p-500-nasdaq-futures-gain-amid-uptick-in-chipmaker-stocks-meta-ant-nvda-avgo-in-focus%2fcNdTUWSRac5&c=13674548424640621529&mkt=en-us)  
  <sub>Stocktwits, 22h ago</sub>  
  U.S. stock indices ended higher on Wednesday, and futures gained on support from a jump in chipmaker stocks, while investors look towards Micron earnings due on Thursday.
- [VanEck Semiconductor ETF (SMH)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d525ce429e8bc1e50b6d489051&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fSMH%2fseasonality%2f&c=1162556414781899623&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [VanEck Semiconductor UCITS ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d525ce429e8bc1e50b6d489051&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dSMH%3aMIL%3aEUR&c=9483271059629103165&mkt=en-us)  
  <sub>FT Markets, 30h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 452.98 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 435.55 (+4.0%), 50d 490.17 (-7.6%), 200d 527.69 (-14.2%); 50d below 200d
Momentum: RSI(14) 50.3 | MACD -16.487 vs signal -20.445 (histogram 3.958)
Returns: 1d +4.8% | 5d +9.6% | 1m -1.5% | 3m -20.9%
52-week range: 339.24 - 668.91 (now 34.5% of the way up)
Volatility: ATR(14) 23.63 (5.2% of price) | annualised 20d 90.2%
Volume: 0.10x the 20-day average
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
Three-year record: +33.6% a year | beta to the market 2.32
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
Weighted price target: +55.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 11.67M | fund size: 5.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Turkey's $140 Billion Reserve Buffer Is Mostly Gold and Borrowed Dollars](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51155f54156bc3c2363a44095e5&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fturkeys-140-billion-reserve-buffer-is-mostly-gold-and-borrowed-dollars-2612%2f&c=2564053353150986322&mkt=en-us)  
  <sub>ainvest, 10h ago</sub>  
  Turkey's gross reserves rebounded to $140.2B, but swap-adjusted net reserves were only $255M after briefly hitting -$112M.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.47 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 29.05 (-5.4%), 50d 30.73 (-10.6%), 200d 37.25 (-26.3%); 50d below 200d
Momentum: RSI(14) 32.9 | MACD -0.955 vs signal -0.852 (histogram -0.102)
Returns: 1d +1.5% | 5d -4.7% | 1m -13.2% | 3m -26.3%
52-week range: 27.06 - 43.74 (now 2.5% of the way up)
Volatility: ATR(14) 0.59 (2.2% of price) | annualised 20d 29.9%
Volume: 0.31x the 20-day average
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
Three-year record: -4.0% a year | beta to the market 0.59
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
Weighted price target: +38.5% above the current prices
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
Shares outstanding: 15.65M | fund size: 429.91M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard Real Estate ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e6e113452c86cd241ead9d7151&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvanguard-real-estate-index-fund-etf-shares-us9229085538&c=9598478002496943441&mkt=en-us)  
  <sub>Business Insider, 11h ago</sub>  
  Latest quote: 94.84 0.00 (0.00%) No data available Try again later Snapshot Updated Dec 17, 2026 07:06:01 AM ET Historical Prices No data available Try again later ...
- [不动产信托指数ETF-Vanguard收涨0.23%，成交额3.26亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e6e113452c86cd241ead9d7151&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkektaa0978890.shtml&c=10490792635207810454&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，不动产信托指数ETF-Vanguard（VNQ）收涨0.23%，报94.84美元，成交额3.26亿美元，市值384.01亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.05 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 95.07 (-0.0%), 50d 94.26 (+0.8%), 200d 95.05 (-0.0%); 50d below 200d
Momentum: RSI(14) 50.1 | MACD 0.086 vs signal 0.244 (histogram -0.158)
Returns: 1d +0.2% | 5d +0.7% | 1m +0.2% | 3m +2.3%
52-week range: 87.00 - 100.95 (now 57.7% of the way up)
Volatility: ATR(14) 1.31 (1.4% of price) | annualised 20d 14.2%
Volume: 0.06x the 20-day average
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
Three-year record: +6.4% a year | beta to the market 0.78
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
Weighted price target: +12.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 370.18M | fund size: 35.19B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should You Invest in the Invesco Biotechnology & Genome ETF (PBE)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d0408e45e083d82982f3de760f&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fshould-you-invest-in-the-invesco-biotechnology-and-genome-etf-pbe-2612%2f&c=92415005692859912&mkt=en-us)  
  <sub>ainvest, 10h ago</sub>  
  Invesco Biotechnology & Genome ETF carries a Zacks ETF Rank of 3 (Hold), which is based on expected asset class return, expense ratio, and momentum, among other factors. Thus, PBE is a good option for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 158.99 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 156.81 (+1.4%), 50d 153.66 (+3.5%), 200d 146.38 (+8.6%); 50d above 200d
Momentum: RSI(14) 54.5 | MACD 1.124 vs signal 1.490 (histogram -0.366)
Returns: 1d +1.6% | 5d +1.6% | 1m +9.4% | 3m +1.4%
52-week range: 118.78 - 169.55 (now 79.2% of the way up)
Volatility: ATR(14) 4.24 (2.7% of price) | annualised 20d 36.9%
Volume: 0.10x the 20-day average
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
Three-year record: +22.1% a year | beta to the market 0.87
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
Share count change: 1 week: +1.7% (182.97M) over 7d | 1 month: -3.3% (-385.76M) over 30d | 3 months: -3.2% (-362.88M) over 90d
Shares outstanding: 70.09M | fund size: 11.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [NAHB Housing Market Index: Builder Sentiment At 15-Year Low](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e88cf644cc8149850c0e933aad&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978478-nahb-housing-market-index-builder-sentiment-at-15-year-low&c=9723370986960264029&mkt=en-us)  
  <sub>Seeking Alpha, 20h ago</sub>  
  Builder confidence hit its lowest level in nearly 15 years in December as elevated mortgage rates, rising costs, and economic uncertainty continue to affect the housing market.
- [房屋建筑商指数ETF-SPDR收跌0.32%，成交额1.83亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e88cf644cc8149850c0e933aad&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkektai7419731.shtml&c=13428788414523176073&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，房屋建筑商指数ETF-SPDR（XHB）收跌0.32%，报95.5美元，成交额1.83亿美元，市值15.33亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 94.85 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 100.43 (-5.6%), 50d 99.77 (-4.9%), 200d 102.91 (-7.8%); 50d below 200d
Momentum: RSI(14) 37.3 | MACD -1.109 vs signal -0.188 (histogram -0.921)
Returns: 1d -0.7% | 5d -4.9% | 1m -4.3% | 3m -1.6%
52-week range: 92.84 - 121.36 (now 7.0% of the way up)
Volatility: ATR(14) 2.60 (2.7% of price) | annualised 20d 29.9%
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
Three-year record: +1.2% a year | beta to the market 1.24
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
Weighted price target: +9.9% above the current prices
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
Share count change: 1 week: +5.4% (78.77M) over 7d | 1 month: +1.0% (15.41M) over 30d | 3 months: +19.0% (244.64M) over 90d
Shares outstanding: 16.14M | fund size: 1.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [IYM: Materials Dashboard For December](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e4379e4ee68feb1961d1cdfd5c&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978344-iym-materials-dashboard-for-december&c=5644731155748691556&mkt=en-us)  
  <sub>Seeking Alpha, 30h ago</sub>  
  The iShares U.S. Basic Materials ETF offers broader sector exposure, but XLB is better suited for long-term and tactical positions.
- [State Street Materials Select Sector SPDR ETF (XLB)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e4379e4ee68feb1961d1cdfd5c&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLB%2fnews%2f&c=17549822898564957709&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [10 small-cap U.S. materials stocks with strongest momentum grades include MYE, SCL, FTK, SXC](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e4379e4ee68feb1961d1cdfd5c&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683797-10-mid-cap-us-materials-stocks-with-strongest-momentum-grades-include-mye-scl-ftk-sxc&c=17768197018667361346&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  Four mid-cap U.S. materials stocks earn A+ momentum grades, with YTD gains from 29.29% to 38.84%; Ryerson Holding earns an A.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.97 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 50.42 (-4.8%), 50d 51.09 (-6.1%), 200d 51.03 (-6.0%); 50d above 200d
Momentum: RSI(14) 34.2 | MACD -0.775 vs signal -0.367 (histogram -0.408)
Returns: 1d +0.1% | 5d -3.6% | 1m -5.6% | 3m -4.0%
52-week range: 45.17 - 53.90 (now 32.1% of the way up)
Volatility: ATR(14) 1.00 (2.1% of price) | annualised 20d 27.6%
Volume: 0.14x the 20-day average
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
Three-year record: +6.1% a year | beta to the market 0.72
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.71 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.9% above the current prices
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
Shares outstanding: 71.92M | fund size: 3.45B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [State Street Communication Services Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d3800e4b45960b87a4fafa3575&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-communication-services-select-sector-spdr-etf-us81369y8527&c=14034705741925362224&mkt=en-us)  
  <sub>Business Insider, 20h ago</sub>  
  State Street Communication Services Select Sector SPDR ETF price chart Latest quote: 108.80 0.00 (0.00%) No data available Try again later Snapshot Updated Dec 17, 2026 07:52:20 AM ET Historical ...
- [Meta expands Muse AI agent to India after EU rollout — targets market with over 500M WhatsApp users](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d3800e4b45960b87a4fafa3575&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fmeta-expands-muse-ai-agent-to-india-after-eu-rollout-targets-market-with-over-500m-whatsapp-users%2far-AA2jI6Sq&c=16733279092391382919&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 24h ago</sub>  
  Muse is available in India through iOS and WhatsApp for users aged 18 and older, with an Android rollout coming soon, Meta said.
- [State Street Communication Services Select Sector SPDR ETF (XLC)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d3800e4b45960b87a4fafa3575&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLC%2fnews%2f&c=6150397223429274647&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [Bandwidth, Bumble lead small-cap communication services stocks with top momentum scores](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d3800e4b45960b87a4fafa3575&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683323-bandwidth-bumble-lead-small-cap-communication-services-stocks-with-top-momentum-scores&c=13735066240725055381&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Bandwidth and Bumble top small-cap communication services stocks with A+ momentum grades; Bumble rose 104.08% in six months.
- [SPDR通信服务ETF收涨0.73%，成交额8.11亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d3800e4b45960b87a4fafa3575&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszv1581164.shtml&c=14491464994740907886&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，SPDR通信服务ETF（XLC）收涨0.73%，报108.8美元，成交额8.11亿美元，市值220.86亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 110.04 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 108.02 (+1.9%), 50d 107.35 (+2.5%), 200d 111.33 (-1.2%); 50d below 200d
Momentum: RSI(14) 54.8 | MACD 0.806 vs signal 0.785 (histogram 0.021)
Returns: 1d +1.1% | 5d +0.5% | 1m +4.5% | 3m -0.7%
52-week range: 99.90 - 120.08 (now 50.2% of the way up)
Volatility: ATR(14) 2.32 (2.1% of price) | annualised 20d 27.3%
Volume: 0.07x the 20-day average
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
Three-year record: +16.3% a year | beta to the market 0.80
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
Weighted price target: +25.9% above the current prices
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
Share count change: 1 week: +3.5% (784.82M) over 7d | 1 month: +5.6% (1.22B) over 30d | 3 months: +6.9% (1.48B) over 90d
Shares outstanding: 208.42M | fund size: 22.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Energy ETF holdings and concentration: XLE and VDE compared after the selloff](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4bc31624dceb2f43d397f275dbb&url=https%3a%2f%2fuk.finance.yahoo.com%2fnews%2fenergy-etf-holdings-concentration-xle-210657119.html&c=17202283197510157332&mkt=en-us)  
  <sub>Yahoo Finance UK, 31h ago</sub>  
  The screen returned several genuine energy funds, and all of them are oversold after a sharp slide. Of the group, Energy Select Sector SPDR (XLE) and Vanguard Energy (VDE) stand out on cost, size, and ...
- [XLE Looks Cheap Against Stocks, But Pricey Against Oil](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4bc31624dceb2f43d397f275dbb&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2fxle-looks-cheap-against-stocks-112803284.html&c=7569077395125931890&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  Both, and neither is much of a guide. One XLE share costs as much as 0.74 barrels of oil. It cost less than that on 92% of days since 1999. Yet a year after days this pricey, XLE was higher 73% of the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.02 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 60.90 (-4.7%), 50d 63.91 (-9.2%), 200d 60.28 (-3.7%); 50d above 200d
Momentum: RSI(14) 34.0 | MACD -1.489 vs signal -1.056 (histogram -0.433)
Returns: 1d +1.5% | 5d -6.1% | 1m -8.4% | 3m -9.8%
52-week range: 44.13 - 70.02 (now 53.7% of the way up)
Volatility: ATR(14) 1.31 (2.3% of price) | annualised 20d 24.0%
Volume: 0.15x the 20-day average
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
Three-year record: +14.1% a year | beta to the market -0.04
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
  Natural gas: 3,811.0 billion cubic feet, -23.0 on the week (a draw), 92% percentile over 52 weeks -- high for the time of year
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
Weighted price target: +22.9% above the current prices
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
Shares outstanding: 186.42M | fund size: 10.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [BAC, GS among mega-cap financial stocks with low momentum grades](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4caf9944650b8bff7b48f8926a8&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683467-bac-gs-among-mega-cap-financial-stocks-with-low-momentum-grades&c=7451836195749713806&mkt=en-us)  
  <sub>Seeking Alpha, 25h ago</sub>  
  Bank of America and Goldman Sachs post D+ momentum grades, with shares down 19.62% and 11.97% year to date, respectively.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.50 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 55.52 (-3.6%), 50d 56.15 (-4.7%), 200d 54.32 (-1.5%); 50d above 200d
Momentum: RSI(14) 35.2 | MACD -0.850 vs signal -0.477 (histogram -0.373)
Returns: 1d +0.6% | 5d -2.1% | 1m -6.3% | 3m -4.2%
52-week range: 47.81 - 59.20 (now 50.0% of the way up)
Volatility: ATR(14) 0.89 (1.7% of price) | annualised 20d 18.4%
Volume: 0.09x the 20-day average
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
Three-year record: +14.0% a year | beta to the market 0.57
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
Weighted price target: +14.1% above the current prices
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
Shares outstanding: 883.44M | fund size: 47.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the Invesco S&P SmallCap Industrials ETF (PSCI)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d9393f4fd083bf2eecc2a78553&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fshould-you-invest-in-the-invesco-s-p-smallcap-industrials-etf-psci%2far-AA2jMk0O&c=802876779140130076&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Looking for broad exposure to the Industrials - Broad segment of the equity market? You should consider the Invesco S&P SmallCap Industrials ETF (PSCI), a passively managed exchange traded fund ...
- [Struggling Industrials ETF Sees Options Volume Spike](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d9393f4fd083bf2eecc2a78553&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2foptions%2farticles%2fstruggling-industrials-etf-sees-options-165158878.html&c=8222406989403116388&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  Industrial Select Sector SPDR Fund (XLI) is heading for a third-straight loss, and is back below $160. As investors wrangle with the shaky AI trade to end the year, industrials are caught in the ...
- [FIW: Water ETF With Soft Performance And Unconvincing Factor Mix, A Hold](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d9393f4fd083bf2eecc2a78553&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978364-fiw-water-etf-with-soft-performance-and-unconvincing-factor-mix-a-hold&c=5948528015991810739&mkt=en-us)  
  <sub>Seeking Alpha, 29h ago</sub>  
  The industrials-heavy First Trust Water ETF portfolio is relatively expensive, has healthy yet not perfect quality, and its growth and GARP characteristics are too weak.
- [State Street Industrial Select Sector SPDR ETF (XLI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d9393f4fd083bf2eecc2a78553&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLI%2fseasonality%2f&c=12205450349785082477&mkt=en-us)  
  <sub>Yahoo Finance, 23h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 162.04 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 164.64 (-1.6%), 50d 166.45 (-2.7%), 200d 172.41 (-6.0%); 50d below 200d
Momentum: RSI(14) 44.3 | MACD -1.409 vs signal -0.742 (histogram -0.667)
Returns: 1d +1.2% | 5d -0.3% | 1m -1.6% | 3m -4.5%
52-week range: 153.53 - 186.51 (now 25.8% of the way up)
Volatility: ATR(14) 3.22 (2.0% of price) | annualised 20d 29.0%
Volume: 0.09x the 20-day average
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
Three-year record: +13.7% a year | beta to the market 0.97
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
Weighted price target: +25.6% above the current prices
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
Shares outstanding: 136.63M | fund size: 22.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Retirees never bought Palantir. Their tech ETF did, after its 2,600% run](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d113e24d6da08780ddf064b1f1&url=https%3a%2f%2fwww.msn.com%2ftr-tr%2ffinans%2fekonomi%2fretirees-never-bought-palantir-their-tech-etf-did-after-its-2-600-run%2far-AA2jFUcE&c=1281548987255369402&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 30h ago</sub>  
  Quick ReadPalantir (PLTR) has soared about 2,661% since 2022, and retirees in tech funds now own it automatically without ever choosing to buy.XLK and VGT added Palantir after a 479% surge, then grew ...
- [NVDA rallies ahead of Lutnick testimony — Yardeni Research flags unresolved risks around China, chip rentals](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d113e24d6da08780ddf064b1f1&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fnvda-rallies-ahead-of-lutnick-testimony-yardeni-research-flags-unresolved-risks-around-china-chip-rentals%2far-AA2jMvyl&c=3221460013609491416&mkt=en-us)  
  <sub>Stocktwits on MSN, 9h ago</sub>  
  Mike Rounds questioned why Commerce waited until November 2026 to blacklist Megaspeed when Nvidia had stopped sales to the company in June 2025. ・Lutnick said Commerce requested financial information ...
- [Forget Nvidia: A Better Way To Aggressively Ride A Tech Rebound](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d113e24d6da08780ddf064b1f1&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978415-forget-nvidia-better-way-to-aggressively-ride-tech-rebound&c=3105248526652731162&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  TECL, down 73% from its peak, offers an aggressive way to participate in a potential tech sector recovery. Conservative position sizing and no rebalancing can create an asymmetric payoff while ...
- [Lattice Semiconductor advances 10% to set new 52-week high](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d113e24d6da08780ddf064b1f1&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683515-lattice-semiconductor-advances-10-to-set-new-52-week-high&c=2210088719073248966&mkt=en-us)  
  <sub>Seeking Alpha, 27h ago</sub>  
  Lattice Semiconductor shares rise 10% above their 52-week high of $163.19 as technology stocks advance, with XLK up 3% and QQQ over 2%.
- [Apple and Micron Sign $8.5B Chip Deal, S&P 500 Enters Correction](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4d113e24d6da08780ddf064b1f1&url=https%3a%2f%2fwww.kucoin.com%2fnews%2fflash%2fapple-and-micron-sign-8-5b-chip-deal-s-p-500-enters-correction&c=18114661321366534962&mkt=en-us)  
  <sub>kucoin, 16h ago</sub>  
  One, HeadlineApple signs an $8.5 billion domestic memory chip agreement with Micron, leading semiconductor stocks to surge. Micron (MU) rose 7.88% to $801.79, t ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 161.49 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 158.78 (+1.7%), 50d 171.86 (-6.0%), 200d 172.98 (-6.6%); 50d below 200d
Momentum: RSI(14) 49.0 | MACD -4.002 vs signal -4.656 (histogram 0.655)
Returns: 1d +3.2% | 5d +4.7% | 1m -1.1% | 3m -14.8%
52-week range: 127.50 - 202.00 (now 45.6% of the way up)
Volatility: ATR(14) 5.53 (3.4% of price) | annualised 20d 55.2%
Volume: 0.08x the 20-day average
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
Three-year record: +17.3% a year | beta to the market 1.64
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
Weighted price target: +37.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 272.06M | fund size: 43.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [McCormick & Company stock: Is MKC underperforming the consumer staples sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e030a34f5b9119f0955bacd893&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fmccormick-company-stock-is-mkc-underperforming-the-consumer-staples-sector%2far-AA2jMx0u&c=7921125323166853802&mkt=en-us)  
  <sub>Barchart on MSN, 12h ago</sub>  
  McCormick & Company, Incorporated (MKC) is a leading food company headquartered in Hunt Valley, Maryland. The company manufactures, markets, and distributes spices, herbs, seasoning mixes, condiments, ...
- [State Street Consumer Staples Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e030a34f5b9119f0955bacd893&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-consumer-staples-select-sector-spdr-etf-us81369y3080&c=16616874451488262208&mkt=en-us)  
  <sub>Insider, 19h ago</sub>  
  Live State Street Consumer Staples Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [These 10 consumer staples stocks are the sector's biggest winners heading into year-end](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e030a34f5b9119f0955bacd893&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683760-these-10-consumer-staples-stocks-are-the-sectors-biggest-winners-heading-into-year-end&c=15055219220667019259&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  The S&P 500 Consumer Staples sector is up 12.9% year to date, while The Chefs' Warehouse leads individual stocks with an 82.79% gain.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 87.47 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 90.62 (-3.5%), 50d 89.46 (-2.2%), 200d 85.23 (+2.6%); 50d above 200d
Momentum: RSI(14) 36.2 | MACD -0.423 vs signal 0.220 (histogram -0.642)
Returns: 1d -0.3% | 5d -2.7% | 1m -4.4% | 3m +5.6%
52-week range: 76.62 - 92.68 (now 67.6% of the way up)
Volatility: ATR(14) 1.38 (1.6% of price) | annualised 20d 14.7%
Volume: 0.09x the 20-day average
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
Weighted price target: +11.7% above the current prices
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
Shares outstanding: 210.17M | fund size: 18.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Utilities Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4e251bc416387006317ce1e0a66&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-utilities-select-sector-spdr-etf-us81369y8865&c=2952486274783004614&mkt=en-us)  
  <sub>Insider, 14h ago</sub>  
  Live State Street Utilities Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 42.17 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 43.26 (-2.5%), 50d 42.99 (-1.9%), 200d 44.09 (-4.3%); 50d below 200d
Momentum: RSI(14) 40.0 | MACD -0.281 vs signal -0.016 (histogram -0.265)
Returns: 1d +0.5% | 5d -1.6% | 1m -2.9% | 3m +2.6%
52-week range: 39.25 - 47.73 (now 34.5% of the way up)
Volatility: ATR(14) 0.63 (1.5% of price) | annualised 20d 16.2%
Volume: 0.09x the 20-day average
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
Three-year record: +12.7% a year | beta to the market 0.31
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
Ratings by weight: buy 79.7% | hold 20.3% | sell 0.0% (mean 2.06 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.4% above the current prices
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
Shares outstanding: 163.27M | fund size: 6.89B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Alnylam, Boston Scientific, leads large-cap healthcare laggards with low momentum grades](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ce6ec242c5a4ecca2eed44ca1c&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2falnylam-boston-scientific-leads-large-cap-healthcare-laggards-with-low-momentum-grades%2far-AA2jGSso&c=5085946118904834110&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 32h ago</sub>  
  Large- and mega-cap U.S. healthcare stocks, including Alnylam Pharmaceuticals (ALNY), Boston Scientific Corporation (BSX), and Zoetis (ZTS), have experienced notable downward pressure year to date, ...
- [State Street Health Care Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ce6ec242c5a4ecca2eed44ca1c&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-health-care-select-sector-spdr-etf-us81369y2090&c=932635043513092811&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live State Street Health Care Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [State Street Health Care Select Sector SPDR ETF (XLV)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ce6ec242c5a4ecca2eed44ca1c&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLV%2fseasonality%2f&c=913410627063503730&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [同赛道医械公司都在跌，TMDX跌得算多的吗？](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4ce6ec242c5a4ecca2eed44ca1c&url=https%3a%2f%2fcj.sina.com.cn%2farticles%2fview%2f8390257171%2f1f4192a1307201e25q&c=15174751362546489549&mkt=en-us)  
  <sub>cj, 16h ago</sub>  
  先看一组具体数据：2026年12月17日，TransMedics Group（TMDX）收跌3.71%，报90.41美元，成交额8100.27万美元，换手率2.6%。同一天的市场背景是，医疗保健板块整体承压，XLV（医疗保健精选行业ETF）此前因辉瑞2027年指引偏弱连续下跌，叠加美联储政策预期的扰动，整个板块情绪偏谨慎。 要判断TMDX这次跌得算不算多，得先把板块整体的波动幅度和个股自身的弹性放 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 176.19 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 181.14 (-2.7%), 50d 181.17 (-2.7%), 200d 163.05 (+8.1%); 50d above 200d
Momentum: RSI(14) 38.3 | MACD -1.261 vs signal -0.223 (histogram -1.039)
Returns: 1d -0.1% | 5d -1.9% | 1m -4.9% | 3m +4.6%
52-week range: 142.84 - 189.66 (now 71.2% of the way up)
Volatility: ATR(14) 3.08 (1.7% of price) | annualised 20d 20.1%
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
Three-year record: +11.3% a year | beta to the market 0.39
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
Weighted price target: +17.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 197.42M | fund size: 34.78B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Lindblad Expeditions, SharkNinja lead consumer discretionary stock winners in 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f4dec3c4475aa3b8e21329cf759f&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683442-lindblad-expeditions-sharkninja-lead-consumer-discretionary-stock-winners-in-2026&c=17251479114227150623&mkt=en-us)  
  <sub>Seeking Alpha, 29h ago</sub>  
  Lindblad Expeditions leads consumer discretionary stocks with a 179.68% year-to-date gain, followed by SharkNinja at 117.45% in 2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 114.44 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 117.10 (-2.3%), 50d 116.59 (-1.8%), 200d 115.42 (-0.8%); 50d above 200d
Momentum: RSI(14) 42.9 | MACD -0.827 vs signal -0.165 (histogram -0.663)
Returns: 1d +1.0% | 5d +0.1% | 1m -2.3% | 3m +3.1%
52-week range: 105.66 - 124.52 (now 46.6% of the way up)
Volatility: ATR(14) 2.26 (2.0% of price) | annualised 20d 26.1%
Volume: 0.08x the 20-day average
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
Three-year record: +9.1% a year | beta to the market 0.97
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.81 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 120.25M | fund size: 13.76B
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
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.65 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 10.75 (-0.9%), 50d 11.27 (-5.5%), 200d 10.48 (+1.7%); 50d above 200d
Momentum: RSI(14) 43.4 | MACD -0.157 vs signal -0.157 (histogram 0.001)
Returns: 1d +0.9% | 5d +0.5% | 1m -2.7% | 3m -3.6%
52-week range: 9.02 - 12.47 (now 47.2% of the way up)
Volatility: ATR(14) 0.18 (1.7% of price) | annualised 20d 31.1%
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
Cost of holding this fund instead of sugar itself: -8.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -3.6%, commodity +1.3%, gap -4.9% | 6 months: fund +13.9%, commodity +29.4%, gap -15.5% | 12 months: fund +10.2%, commodity +18.6%, gap -8.4%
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
Share count change: 1 week: +1.0% (402.37K) over 7d | 1 month: -29.7% (-16.71M) over 30d | 3 months: -26.6% (-14.36M) over 90d
Shares outstanding: 3.72M | fund size: 39.61M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming CANE)

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wheat futures fall on dollar strength; US ethanol production hits record high](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f528b9fc4ea7a00da04f65143ce6&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fwheat-futures-fall-on-dollar-strength-us-ethanol-production-hits-record-high%2far-AA2jItFX&c=5277612596828993924&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 23h ago</sub>  
  U.S. wheat futures fell sharply Wednesday, as the U.S. dollar index rose to its highest since March 2025, weighing on demand for grain exported from America, while abundant, cheaper supplies from the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 16.65 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 17.11 (-2.7%), 50d 17.44 (-4.5%), 200d 18.12 (-8.1%); 50d below 200d
Momentum: RSI(14) 34.2 | MACD -0.208 vs signal -0.165 (histogram -0.042)
Returns: 1d +0.4% | 5d -1.5% | 1m -3.5% | 3m -15.5%
52-week range: 16.47 - 20.29 (now 4.7% of the way up)
Volatility: ATR(14) 0.22 (1.3% of price) | annualised 20d 14.8%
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
Cost of holding this fund instead of corn itself: -5.8% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -15.5%, commodity -16.9%, gap +1.4% | 6 months: fund -1.8%, commodity +5.0%, gap -6.8% | 12 months: fund -5.3%, commodity +0.5%, gap -5.8%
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
Share count change: 1 week: +2.2% (2.87M) over 7d | 1 month: +28.4% (29.56M) over 30d | 3 months: -2.9% (-3.99M) over 90d
Shares outstanding: 8.02M | fund size: 133.56M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Copper (CPER) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How Tight Supplies Could Support Commodity Prices In 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51e43e04ab391aca6619c125503&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978596-how-tight-supplies-support-commodity-prices-2027&c=10209981728290127329&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  While rising interest rates and global growth concerns are a headwind, tight supply could lift prices for oil, gold and copper in 2027, says Hussein Allidina.
- [United States Copper Index Fund, LP (CPER)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51e43e04ab391aca6619c125503&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fCPER%2fnews%2f&c=9153044867511611605&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.33 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 32.90 (-1.7%), 50d 36.35 (-11.1%), 200d 37.64 (-14.1%); 50d below 200d
Momentum: RSI(14) 37.5 | MACD -1.214 vs signal -1.273 (histogram 0.059)
Returns: 1d +2.1% | 5d -1.3% | 1m -10.2% | 3m -19.6%
52-week range: 31.47 - 41.43 (now 8.6% of the way up)
Volatility: ATR(14) 0.73 (2.3% of price) | annualised 20d 29.9%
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
Cost of holding this fund instead of copper itself: -4.5% a year -- a steady drag
Measured: 3 months: fund -19.6%, commodity -17.9%, gap -1.8% | 6 months: fund -16.8%, commodity -14.8%, gap -2.0% | 12 months: fund -1.7%, commodity +2.8%, gap -4.5%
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
Share count change: 1 week: +4.9% (23.44M) over 7d | 1 month: -15.0% (-87.61M) over 30d | 3 months: -21.3% (-134.94M) over 90d
Shares outstanding: 15.38M | fund size: 497.34M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [KGLD: Gold's Selloff Has Tested The Distribution, I'm Turning Cautious](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51a22b346ed845ab9ee430bc988&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4977857-kgld-golds-selloff-has-tested-the-distribution-im-turning-cautious&c=13409236336637107569&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  KGLD's 17.03% yield and gold exposure appeal to income investors, but its distribution fell 14% to $0.30; more gold weakness could force another cut.
- [Gold's Latest Comeback Runs Into Major Fed Problem](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51a22b346ed845ab9ee430bc988&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2fgolds-latest-comeback-runs-major-113536261.html&c=9932979875754868290&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  According to CME's FedWatch Tool, traders are pricing in an 80% probability of another interest rate hike in January. Meanwhile, the World Gold Council reported $1.6 billion in global gold ETF ...
- [A 65-Year-Old Retiree Has $250,000 in Gold. Her Fund Charges $1,000 a Year, and Over Gold’s Last 20 Years a Cheaper Fund Would Have Left Her $86,000 More](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51a22b346ed845ab9ee430bc988&url=https%3a%2f%2f247wallst.com%2fpersonal-finance%2f2026%2f12%2f16%2fa-65-year-old-retiree-has-250000-in-gold-her-fund-charges-1000-a-year-and-over-golds-last-20-years-a-cheaper-fund-would-have-left-her-86000-more%2f&c=8194944541438156811&mkt=en-us)  
  <sub>24/7 Wall St., 26h ago</sub>  
  A 65-year-old retiree keeps $250,000 in gold. Over gold's last 20 years, that grew to about $1.39 million in GLD. At GLDM's 0.10% fee, the same gold would have left her about $86,000 more.
- [GLD - SPDR Gold Shares ETF Momentum Grade & Price Performance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51a22b346ed845ab9ee430bc988&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fGLD%2fmomentum%2fperformance&c=4663962305404745519&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  SPDR Gold Shares ETF (GLD) stock price is 335.09 and SPDR Gold Shares ETF (GLD) 10-day simple moving average is 342.19. SPDR Gold Shares ETF (GLD) stock price is 335.09 and SPDR Gold Shares ETF (GLD) ...
- [Gold bears aren’t out of the woods yet, but BTIG sees a bullish setup for gold, silver ETFs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51a22b346ed845ab9ee430bc988&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fgold-bears-aren-t-out-of-the-woods-yet-but-btig-sees-a-bullish-setup-for-gold-silver-etfs%2far-AA2jI2cU&c=14131844666168253722&mkt=en-us)  
  <sub>Benzinga on MSN, 30h ago</sub>  
  BTIG strategist Jonathan Krinsky sees further upside for SPDR Gold Shares (NYSE:GLD), iShares Silver Trust (NYSE:SLV) and VanEck Gold Miners ETF (NYSE:GDX), even as the broader precious-metals trend ...
- [BTIG's Krinsky Sees Tactical Upside for Gold and Silver ETFs Even as the Bear Trend Holds](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51a22b346ed845ab9ee430bc988&url=https%3a%2f%2ffinance.biggo.com%2fnews%2f15154b9c-1da5-462d-b5b4-ce2fd21cb042&c=9602440431869041697&mkt=en-us)  
  <sub>finance.biggo, 30h ago</sub>  
  BTIG strategist Jonathan Krinsky sees further tactical upside in gold and silver ETFs even as the primary precious-metals trend stays bearish.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 336.45 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 336.75 (-0.1%), 50d 356.50 (-5.6%), 200d 394.10 (-14.6%); 50d below 200d
Momentum: RSI(14) 43.7 | MACD -4.859 vs signal -5.834 (histogram 0.975)
Returns: 1d +0.4% | 5d -0.5% | 1m -4.5% | 3m -16.1%
52-week range: 322.87 - 495.90 (now 7.8% of the way up)
Volatility: ATR(14) 7.22 (2.1% of price) | annualised 20d 31.4%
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
Cost of holding this fund instead of gold itself: -0.2% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -16.1%, commodity -16.6%, gap +0.5% | 6 months: fund -13.1%, commodity -13.1%, gap +0.0% | 12 months: fund -15.0%, commodity -14.8%, gap -0.2%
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
Shares outstanding: 260.30M | fund size: 87.58B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold bears aren’t out of the woods yet, but BTIG sees a bullish setup for gold, silver ETFs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51ccdcb475985f3411f2fe3ec6a&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fgold-bears-aren-t-out-of-the-woods-yet-but-btig-sees-a-bullish-setup-for-gold-silver-etfs%2far-AA2jI2cU&c=14131844666168253722&mkt=en-us)  
  <sub>Benzinga on MSN, 30h ago</sub>  
  BTIG strategist Jonathan Krinsky sees further upside for SPDR Gold Shares (NYSE:GLD), iShares Silver Trust (NYSE:SLV) and VanEck Gold Miners ETF (NYSE:GDX), even as the broader precious-metals trend ...
- [BTIG's Krinsky Sees Tactical Upside for Gold and Silver ETFs Even as the Bear Trend Holds](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51ccdcb475985f3411f2fe3ec6a&url=https%3a%2f%2ffinance.biggo.com%2fnews%2f15154b9c-1da5-462d-b5b4-ce2fd21cb042&c=9602440431869041697&mkt=en-us)  
  <sub>finance.biggo, 30h ago</sub>  
  BTIG strategist Jonathan Krinsky sees further tactical upside in gold and silver ETFs even as the primary precious-metals trend stays bearish.
- [银价自峰值暴跌近七成，白银巨头却豪掷26亿美元抢矿! 产业资本重磅押注2027年白银大反攻?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51ccdcb475985f3411f2fe3ec6a&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fhkstock%2fggscyd%2f2026-12-17%2fdoc-inkemqfs0953568.shtml&c=17442454120132055660&mkt=en-us)  
  <sub>新浪财经, 22h ago</sub>  
  在国际白银交易基准价格自历史峰值一度暴跌接近70%且全球投资者们对白银超级牛市能否重启分歧加剧之际，产业资本率先投下重磅信任票。加拿大白银矿业巨头First Majestic Silver (AG.US)宣布以约26亿美元换股收购同行Endeavour Silver (EXK.US)，剑指全球领先的原生白银生产商。
- [白银ETF-iShares收跌0.86%，成交额5.82亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f51ccdcb475985f3411f2fe3ec6a&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-17%2fdoc-inkekszw6586556.shtml&c=17321221166790617671&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月17日，白银ETF-iShares（SLV）收跌0.86%，报38.25美元，成交额5.82亿美元，市值210.38亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.16 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 39.33 (-0.4%), 50d 44.73 (-12.5%), 200d 57.85 (-32.3%); 50d below 200d
Momentum: RSI(14) 42.7 | MACD -1.595 vs signal -1.825 (histogram 0.230)
Returns: 1d +2.4% | 5d -0.3% | 1m -8.2% | 3m -34.7%
52-week range: 36.84 - 105.60 (now 3.4% of the way up)
Volatility: ATR(14) 1.62 (4.1% of price) | annualised 20d 60.7%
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
Cost of holding this fund instead of silver itself: -1.5% a year -- a steady drag
Measured: 3 months: fund -34.7%, commodity -34.7%, gap +0.0% | 6 months: fund -34.2%, commodity -34.4%, gap +0.2% | 12 months: fund -32.2%, commodity -30.6%, gap -1.5%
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 341.45M | fund size: 13.37B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wheat futures fall on dollar strength; US ethanol production hits record high](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f52ee7be4d77a6a993dd02aed005&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fwheat-futures-fall-on-dollar-strength-us-ethanol-production-hits-record-high%2far-AA2jItFX&c=5277612596828993924&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 23h ago</sub>  
  U.S. wheat futures fell sharply Wednesday, as the U.S. dollar index rose to its highest since March 2025, weighing on demand for grain exported from America, while abundant, cheaper supplies from the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.15 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 26.17 (-0.1%), 50d 26.25 (-0.4%), 200d 25.61 (+2.1%); 50d above 200d
Momentum: RSI(14) 49.3 | MACD -0.007 vs signal 0.011 (histogram -0.018)
Returns: 1d +0.8% | 5d -1.3% | 1m +1.1% | 3m -5.5%
52-week range: 21.71 - 28.14 (now 69.1% of the way up)
Volatility: ATR(14) 0.27 (1.0% of price) | annualised 20d 12.7%
Volume: 0.18x the 20-day average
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
Cost of holding this fund instead of soybeans itself: 0.1% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -5.5%, commodity -4.4%, gap -1.1% | 6 months: fund +7.7%, commodity +10.9%, gap -3.2% | 12 months: fund +17.3%, commodity +17.2%, gap +0.1%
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
Share count change: 1 week: +1.6% (597.35K) over 7d | 1 month: -4.0% (-1.57M) over 30d | 3 months: -13.4% (-5.90M) over 90d
Shares outstanding: 1.45M | fund size: 37.96M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Natural Gas Has No Single Price. The 15-Minute Question Is a Weather Bet.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f526f81341f8857bc74e10a91692&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fnatural-gas-has-no-single-price-the-15-minute-question-is-a-weather-bet-2612%2f&c=15830894555023209056&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  January futures at $3.852/MMBtu versus $3.337 for February and $2.473 for March; January’s premium in the 99th ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.24 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 10.33 (-0.8%), 50d 10.18 (+0.7%), 200d 10.78 (-4.9%); 50d below 200d
Momentum: RSI(14) 48.7 | MACD 0.196 vs signal 0.149 (histogram 0.046)
Returns: 1d -6.4% | 5d -9.4% | 1m +2.0% | 3m -1.6%
52-week range: 9.00 - 16.90 (now 15.8% of the way up)
Volatility: ATR(14) 0.47 (4.6% of price) | annualised 20d 64.0%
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
Cost of holding this fund instead of natural gas itself: -10.0% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -1.6%, commodity +26.3%, gap -27.9% | 6 months: fund -12.7%, commodity +13.8%, gap -26.5% | 12 months: fund -15.3%, commodity -5.3%, gap -10.0%
A commodity fund holds futures, not natural gas, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-12-04 (published the following Wednesday)
  Natural gas: 3,811.0 billion cubic feet, -23.0 on the week (a draw), 92% percentile over 52 weeks -- high for the time of year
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 12.08M | fund size: 123.81M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 135.96 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 136.49 (-0.4%), 50d 146.80 (-7.4%), 200d 134.18 (+1.3%); 50d above 200d
Momentum: RSI(14) 46.7 | MACD -3.754 vs signal -3.740 (histogram -0.014)
Returns: 1d +2.7% | 5d -0.3% | 1m -3.1% | 3m -11.6%
52-week range: 67.19 - 169.53 (now 67.2% of the way up)
Volatility: ATR(14) 4.40 (3.2% of price) | annualised 20d 42.7%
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
Share count change: 1 week: +0.0% (0.00) over 12d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 119.10M | fund size: 16.19B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming USO)

### Wheat (WEAT) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wheat futures fall on dollar strength; US ethanol production hits record high](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f52b694c473ca0674cf18f5675b4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fwheat-futures-fall-on-dollar-strength-us-ethanol-production-hits-record-high%2far-AA2jItFX&c=5277612596828993924&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 23h ago</sub>  
  U.S. wheat futures fell sharply Wednesday, as the U.S. dollar index rose to its highest since March 2025, weighing on demand for grain exported from America, while abundant, cheaper supplies from the ...
- [Teucrium Wheat Fund (WEAT)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b23f52b694c473ca0674cf18f5675b4&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fWEAT%2flatest-news%2f&c=3323095577373490988&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.04 on the week) | 5-year 4.78% (+0.00 on the week) | 10-year 4.95% (+0.02 on the week) | 30-year 5.35% (+0.04 on the week)
Yield curve, 10-year minus 3-month: +0.67 points -- upward sloping (normal)
US dollar index: 106.32 (+0.65 on the week)
Volatility (VIX): 22.02 (-4.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.67% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 19.89 (bar of 2026-12-17), from 502 daily bars
Trend: vs 20d SMA 21.00 (-5.3%), 50d 22.04 (-9.7%), 200d 23.58 (-15.6%); 50d below 200d
Momentum: RSI(14) 24.9 | MACD -0.572 vs signal -0.504 (histogram -0.067)
Returns: 1d +0.1% | 5d -3.6% | 1m -9.5% | 3m -23.1%
52-week range: 19.88 - 28.00 (now 0.1% of the way up)
Volatility: ATR(14) 0.35 (1.7% of price) | annualised 20d 15.3%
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
Cost of holding this fund instead of wheat itself: -7.9% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -23.1%, commodity -23.2%, gap +0.1% | 6 months: fund -13.3%, commodity -9.5%, gap -3.8% | 12 months: fund -0.2%, commodity +7.7%, gap -7.9%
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
Share count change: 1 week: +3.2% (6.36M) over 7d | 1 month: -3.7% (-7.91M) over 30d | 3 months: -25.5% (-70.30M) over 90d
Shares outstanding: 10.34M | fund size: 205.63M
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

