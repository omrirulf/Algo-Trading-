# Daily report

**23 Dec 2026, 16:44 Israel time (14:44 UTC)** · 80 names checked · 0 traded · 73 with a problem

**Run:** started by the outside scheduler (via supabase-cron), 1 minutes after the planned 14:40 UTC.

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
| Argentina (ARGT) · Sector or country | **Stop raised.** At +0.54R, following the price. Stop-loss raised 70.30 → 70.65. |
| US media and communication (XLC) · Sector or country | **Stop raised.** At +2.50R, following the price. Stop-loss raised 110.95 → 111.95. |
| ASML (ASML) · Company | **Holding.** +0.27R, holding 2 shares. Stop-loss 1288.35. |
| Elbit Systems (ESLT) · Company | **Holding.** +2.50R, holding 5 shares. Stop-loss 814.88. |
| HDFC Bank (HDB) · Company | **Holding.** +4.72R, holding 51 shares. Stop-loss 27.66. |
| India (INDA) · Sector or country | **Holding.** +0.47R, holding 2 shares. Stop-loss 53.19. |
| Royal Bank of Canada (RY) · Company | **Holding.** +0.96R, holding 1 shares. Stop-loss 184.05. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML just issued a major warning on the MATCH Act -- and it could be great news for Micron investors](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd86825d484986886b30f8319955&url=https%3a%2f%2fwww.msn.com%2fen-us%2ftechnology%2ftech-companies%2fasml-just-issued-a-major-warning-on-the-match-act-and-it-could-be-great-news-for-micron-investors%2far-AA2kaSlW&c=379900871509881423&mkt=en-us)  
  <sub>The Motley Fool on MSN, 17h ago</sub>  
  The MATCH Act could upend the semiconductor sector.
- [ASML vs. Marvell Technology: Which Stock Is a Better Buy for 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd86825d484986886b30f8319955&url=https%3a%2f%2fwww.fool.com%2fcoverage%2fbetter-buy%2f2026%2f12%2f22%2fasml-vs-marvell-technology-which-stock-is-a-better-buy-for-2027%2f&c=8425759413478653494&mkt=en-us)  
  <sub>The Motley Fool, 23h ago</sub>  
  ASML's net margin reached 34.1% in the 12 months ended Sept. 30, 2026, while Marvell's top 10 customers represent 82% of its total net revenue.
- [Why ASML Holding stock slumped today](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd86825d484986886b30f8319955&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fwhy-asml-holding-stock-slumped-today%2far-AA2k9wlj&c=6008750128119086472&mkt=en-us)  
  <sub>The Motley Fool on MSN, 26h ago</sub>  
  Legislation designed to stem the tide of chip smuggling is sinking the sector.
- [Congress Just Put $4.8 Billion of ASML’s Annual Revenue at Risk. The Long-Term Damage Could Be Even Worse.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd86825d484986886b30f8319955&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f22%2fcongress-just-put-4-8-billion-of-asmls-annual-revenue-at-risk-the-long-term-damage-could-be-even-worse%2f&c=3000326539255716586&mkt=en-us)  
  <sub>24/7 Wall St., 30h ago</sub>  
  Billion of Annual Revenue Now in Play As much as $4.8 billion of ASML (NASDAQ:ASML | ASML Price Prediction) annual revenue could be exposed to the MATCH Act, the chip export package that cleared ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,346.72 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 1,330.40 (+1.2%), 50d 1,451.76 (-7.2%), 200d 1,591.72 (-15.4%); 50d below 200d
Momentum: RSI(14) 47.3 | MACD -20.688 vs signal -40.105 (histogram 19.417)
Returns: 1d -4.4% | 5d +5.9% | 1m +6.4% | 3m -22.8%
52-week range: 1,056.98 - 1,989.44 (now 31.1% of the way up)
Volatility: ATR(14) 60.42 (4.5% of price) | annualised 20d 50.8%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 519.05B
Valuation: trailing P/E 33.24 | forward P/E 21.04 | P/B 1,156.36 | PEG n/a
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
Price target: mean 1,963.88 (+45.8% vs last close), range 825.66 - 2,805.30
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

- [Can Caterpillar Stock Jump 50% From Here?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8f5f6047c895b56164aa7ed329&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fcaterpillar-stock-jump-50-172008063.html&c=10560024967462879862&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  Can Caterpillar stock jump 50% from here? Big rises are normal for it: the stock rose at least that much, counting dividends, in 6 of the 10 calendar years from 2016 to 2025, measured from one close ...
- [Caterpillar Stock (CAT): Why Did AI Drag Down a Digger Maker?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8f5f6047c895b56164aa7ed329&url=https%3a%2f%2fadmiralmarkets.com%2feducation%2farticles%2fshares%2fcaterpillar-stock-cat-ai-data-centres&c=6679028208896010452&mkt=en-us)  
  <sub>Admiral Markets, 23h ago</sub>  
  Caterpillar stock (CAT) closed at $574.32 on 22 December 2026, 46% off its peak. See the $78bn backlog, the Nscale shock, dividends and risks.
- [Caterpillar Shares Slip as the AI Data-center Trade Reverses](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8f5f6047c895b56164aa7ed329&url=https%3a%2f%2fwww.briefs.co%2fnews%2fcaterpillar-shares-slip-as-the-ai-data-center-trade-reverses%2f&c=6485601588130478098&mkt=en-us)  
  <sub>briefs, 29h ago</sub>  
  Caterpillar retreats after AI-driven data-center optimism fades; a paused project could affect $1.4B of backlog and pressure valuations and peers.
- [Investor accuses Caterpillar of inflating data center demand](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8f5f6047c895b56164aa7ed329&url=https%3a%2f%2fwww.courthousenews.com%2finvestor-accuses-caterpillar-of-inflating-data-center-demand%2f&c=10068855377805330922&mkt=en-us)  
  <sub>Courthouse News Service, 31h ago</sub>  
  An investor claims the equipment manufacturer's exectuives made false and misleading statements enriched themselves in the process.
- [Nscale Pause Puts $1.4 Billion of Caterpillar Backlog at Risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8f5f6047c895b56164aa7ed329&url=https%3a%2f%2fwww.briefs.co%2fnews%2fnscale-pause-puts-1-4-billion-of-caterpillar-backlog-at-risk%2f&c=8713373005787372382&mkt=en-us)  
  <sub>briefs, 26h ago</sub>  
  Pause at Nscale could jeopardize up to $1.4B of Caterpillar's $78.1B backlog, pressuring shares amid cooling data-center demand and a weaker 2026 outlook.
- [Caterpillar: A Yellow Machine Traversing Centennial Cycles](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8f5f6047c895b56164aa7ed329&url=https%3a%2f%2feu.36kr.com%2fen%2fp%2f4124114417144068&c=12783940737304950167&mkt=en-us)  
  <sub>eu.36kr, 29h ago</sub>  
  This paper systematically explores Caterpillar Inc.’s centennial growth trajectory, analyzing how the global construction machinery giant successfully navigated multiple economic cycles, industry ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 574.59 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 562.07 (+2.2%), 50d 608.55 (-5.6%), 200d 784.80 (-26.8%); 50d below 200d
Momentum: RSI(14) 49.8 | MACD -11.356 vs signal -18.612 (histogram 7.256)
Returns: 1d -1.2% | 5d +8.7% | 1m +12.6% | 3m -29.2%
52-week range: 510.45 - 1,064.90 (now 11.6% of the way up)
Volatility: ATR(14) 21.49 (3.7% of price) | annualised 20d 43.9%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 262.93B
Valuation: trailing P/E 22.83 | forward P/E 17.85 | P/B 12.24 | PEG n/a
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
Price target: mean 774.76 (+34.8% vs last close), range 575.00 - 1,013.00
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 851.20 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 760.47 (+11.9%), 50d 739.92 (+15.0%), 200d 784.77 (+8.5%); 50d below 200d
Momentum: RSI(14) 72.6 | MACD 36.875 vs signal 24.897 (histogram 11.978)
Returns: 1d -0.6% | 5d +4.0% | 1m +29.8% | 3m +14.6%
52-week range: 571.09 - 1,014.33 (now 63.2% of the way up)
Volatility: ATR(14) 24.14 (2.8% of price) | annualised 20d 24.2%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 39.91B
Valuation: trailing P/E 58.42 | forward P/E 41.79 | P/B 8.73 | PEG n/a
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
Price target: mean 854.83 (+0.4% vs last close), range 739.00 - 945.00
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

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming ESLT)

### Alphabet (Google) (GOOGL) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Alphabet: With Stock Down And Fair Value Up, I'm Back On Board With This Strategy (Rating Upgrade)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8777c84fddbf8faa9fb1518ded&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979879-alphabet-with-stock-down-fair-value-up-im-back-on-board-with-this-strategy-upgrade&c=9961434587400377791&mkt=en-us)  
  <sub>Seeking Alpha, 13h ago</sub>  
  Q3 revenue rose 25% and Cloud grew about 100%, while Search deceleration and heavy CapEx obscure its economic moats.
- [Alphabet just lost another AI safety engineer. What that really means for GOOGL stock.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8777c84fddbf8faa9fb1518ded&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2falphabet-just-lost-another-ai-safety-engineer-what-that-really-means-for-googl-stock%2far-AA2k8AhC&c=12165547634023584086&mkt=en-us)  
  <sub>Barchart on MSN, 31h ago</sub>  
  Alphabet (GOOG) (GOOGL) has a formidable presence in the artificial intelligence (AI) race, bringing together its Gemini models, Google Cloud infrastructure, and AI-powered Search to challenge ...
- [What's going on with Alphabet stock today?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8777c84fddbf8faa9fb1518ded&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fwhats-going-on-with-alphabet-stock-today%2far-AA2k8RU2&c=2132692760620793346&mkt=en-us)  
  <sub>Benzinga on MSN, 29h ago</sub>  
  Alphabet Inc. (NASDAQ:GOOGL) (NASDAQ:GOOG) shares are slipping slightly Tuesday, holding most of Monday’s jump after Google’s new Gemini model matched a top AI rival at a lower cost. Alphabet stock is ...
- [GGLL: Benefits And Risks Of Leveraging Alphabet Inc.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8777c84fddbf8faa9fb1518ded&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979712-ggll-benefits-and-risks-of-leveraging-alphabet&c=13003431666561912794&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  GGLL targets 2x Alphabet’s daily return, but volatile whipsaws can erode returns; it has $848 million in assets and a 0.96% expense ratio.
- [Alphabet Stock Jumped Before Gemini Helium: What Drove It in December 2026?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8777c84fddbf8faa9fb1518ded&url=https%3a%2f%2fadmiralmarkets.com%2fanalytics%2ftraders-blog%2falphabet-stock-gemini-helium-december-2026&c=13811279122563001386&mkt=en-us)  
  <sub>Admiral Markets, 32h ago</sub>  
  Alphabet stock closed at $290.16 on 21 December 2026 after the Gemini Helium launch. See the GOOGL price table, AI cost per task and Q4 dates.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 290.16 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 281.23 (+3.2%), 50d 295.01 (-1.6%), 200d 334.07 (-13.1%); 50d below 200d
Momentum: RSI(14) 54.2 | MACD -3.285 vs signal -5.756 (histogram 2.471)
Returns: 1d +0.0% | 5d +10.5% | 1m +9.4% | 3m -14.1%
52-week range: 262.57 - 402.62 (now 19.7% of the way up)
Volatility: ATR(14) 9.82 (3.4% of price) | annualised 20d 41.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.57T
Valuation: trailing P/E 15.01 | forward P/E 18.84 | P/B 5.41 | PEG n/a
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
Price target: mean 391.76 (+35.0% vs last close), range 300.00 - 500.00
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

- [HDFC Bank stock: Board sets January 16 results meeting](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8a9b054baebae2abe4d21d5bbf&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2fhdfc-bank-stock-board-sets-january-16-results-meeting%2f70695234&c=17557749427054062488&mkt=en-us)  
  <sub>Ad Hoc News, 31h ago</sub>  
  HDFC Bank will hold a board meeting on Saturday, January 16, 2027, to consider and approve unaudited standalone and consolidated results for the quarter and nine months ended December 31, 2026. The ...
- [HDB: Nghị quyết HĐQT về việc nội dung thay đổi liên quan đến khoản trái phiếu chuyển đổi đã phát hành](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8a9b054baebae2abe4d21d5bbf&url=https%3a%2f%2fvietstock.vn%2f2026%2f12%2fhdb-nghi-quyet-hdqt-ve-viec-noi-dung-thay-doi-lien-quan-den-khoan-trai-phieu-chuyen-doi-da-phat-hanh-737-1526587.htm&c=8439476517531066137&mkt=en-us)  
  <sub>Vietstock, 23h ago</sub>  
  23-12-2026 10:15:23+07:00 HDB: Nghị quyết HĐQT về việc nội dung thay đổi liên quan đến khoản trái phiếu chuyển đổi đã phát hành VIETSTOCK HDB: Nghị quyết HĐQT về việc nội dung thay đổi liên quan đến k ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.33 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 28.42 (-0.3%), 50d 25.84 (+9.7%), 200d 24.86 (+14.0%); 50d above 200d
Momentum: RSI(14) 58.5 | MACD 0.708 vs signal 0.881 (histogram -0.173)
Returns: 1d -0.8% | 5d -1.8% | 1m +3.3% | 3m +24.3%
52-week range: 21.36 - 36.54 (now 45.9% of the way up)
Volatility: ATR(14) 0.57 (2.0% of price) | annualised 20d 23.7%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 145.79B
Valuation: trailing P/E 18.40 | forward P/E 19.58 | P/B 11.28 | PEG n/a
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
Price target: mean 31.80 (+12.2% vs last close), range 26.20 - 36.00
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

- [JPMorgan Just Revealed Its Top Stock Picks for 2027. Here Are My 3 Favorites](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd881c9f41b6bf78edce2f2cfa06&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f22%2fjpmorgan-just-revealed-its-top-stock-picks-for-2027-here-are-my-3-favorites%2f&c=18265014520920010870&mkt=en-us)  
  <sub>The Motley Fool, 30h ago</sub>  
  Amazon, Meta Platforms, and Broadcom are my three favorite stocks among JPMorgan Chase's top picks for 2027.
- [J. P. Morgan Asset Management Announces Estimated December 2026 ETF Cash Distributions (TSX:JEPI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd881c9f41b6bf78edce2f2cfa06&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fj-p-morgan-asset-management-175236580.html&c=13049933331822472006&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  J. P. Morgan Asset Management (JPMAM) today announced the estimated December 2026 cash distributions for a selection of JPMorgan Exchange Traded Funds (ETFs) that trade on the Toronto Stock Exchange ...
- [JPMorgan Chase & Co. Raises Stake in Elevra Lithium to 7.97% in Change Notice](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd881c9f41b6bf78edce2f2cfa06&url=https%3a%2f%2fkalkine.com.au%2fnews%2fannouncements%2fjpmorgan-chase-co-raises-stake-in-elevra-lithium-to-797-in-change-notice&c=3326348996502759078&mkt=en-us)  
  <sub>kalkine, 12h ago</sub>  
  Elevra Lithium Ltd (ASX:ELV) has received a substantial holding change notice from JPMorgan Chase & Co. and its affiliates disclosing that their combined relevant interest in the company increased ...
- [JPMorgan Announces Estimated Cash Distributions for the JPMorgan ETFs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd881c9f41b6bf78edce2f2cfa06&url=https%3a%2f%2fwww.manilatimes.net%2f2026%2f12%2f23%2ftmt-newswire%2fglobenewswire%2fjpmorgan-announces-estimated-cash-distributions-for-the-jpmorgan-etfs%2f2496433&c=8084832205981510763&mkt=en-us)  
  <sub>The Manila Times, 23h ago</sub>  
  J. P. Morgan Asset Management (JPMAM)* today announced the estimated December 2026 cash distributions for the below listed JPMorgan ETFs. The JPMorgan ETFs trade on the Toronto Stock Exchange (TSX).

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 308.01 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 310.39 (-0.8%), 50d 325.41 (-5.3%), 200d 325.87 (-5.5%); 50d below 200d
Momentum: RSI(14) 44.8 | MACD -7.283 vs signal -7.893 (histogram 0.610)
Returns: 1d +0.7% | 5d +6.1% | 1m -0.8% | 3m -8.7%
52-week range: 282.84 - 365.18 (now 30.6% of the way up)
Volatility: ATR(14) 6.80 (2.2% of price) | annualised 20d 22.9%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 817.95B
Valuation: trailing P/E 12.86 | forward P/E 12.03 | P/B 2.33 | PEG n/a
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
Price target: mean 369.96 (+20.1% vs last close), range 312.00 - 425.00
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

- [From SpaceX To Apple: Jim Cramer Names 5 Stocks Worth Gifting Your Kids This Christmas](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8b262d4a36adf43bf867c5a784&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fjim-cramer-5-stocks-to-gift-kids-spacex-ant-aapl-lly-amzn%2fcNdKdoARaIK&c=15113712809714957180&mkt=en-us)  
  <sub>Stocktwits, 21h ago</sub>  
  CNBC’s Jim Cramer recommended investing in SpaceX, Anthropic, Eli Lilly, Amazon and Apple alongside S&P 500 index funds as gifts for your kids this Christmas.
- [How Eli Lilly (LLY) Grew Revenue 39% as Drug Prices Fell 15%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8b262d4a36adf43bf867c5a784&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2feli-lilly-lly-grew-revenue-001543949.html&c=671529653180371767&mkt=en-us)  
  <sub>Yahoo Finance, 23h ago</sub>  
  Eli Lilly and Company (NYSE:LLY) ranks ninth among the 10 non-tech stocks that beat the leading AI chipmaker over five years. Imagine two investors each putting $10,000 to work on November 30, 2021, ...
- [Eli Lilly: The Market Is Getting Harder To Convince](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8b262d4a36adf43bf867c5a784&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979876-eli-lilly-the-market-is-getting-harder-to-convince&c=6093245847688054525&mkt=en-us)  
  <sub>Seeking Alpha, 14h ago</sub>  
  Foundayo adds an oral GLP-1 option with early payer coverage, and 36.89x forward earnings leave little room for misses.
- [Juan R. Luciano Acquires 12.1088 Eli Lilly Shares via Director Deferral Plan on December 21, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8b262d4a36adf43bf867c5a784&url=https%3a%2f%2fkalkinemedia.com%2fus%2fnews%2fannouncements%2fjuan-r-luciano-acquires-121088-eli-lilly-shares-via-director-deferral-plan-on-december-21-2026&c=17144358411734724226&mkt=en-us)  
  <sub>Kalkine Media, 24h ago</sub>  
  On December 22, 2026, Director Juan R. Luciano submitted a Form 4 to the SEC, revealing the purchase of 12.1088 shares of Eli Lilly & Co common stock on December 21, 2026, acquired through the Lilly ...
- [Lilly counts 15 M&A deals and billions in projected revenue after meteoric 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8b262d4a36adf43bf867c5a784&url=https%3a%2f%2fwww.biospace.com%2fbusiness%2flilly-counts-15-m-a-deals-and-billions-in-projected-revenue-after-meteoric-2026&c=11750152801210423009&mkt=en-us)  
  <sub>BioSpace, 32h ago</sub>  
  After buying 15 companies this year, Eli Lilly is poised for billions in revenue across obesity, diabetes, oncology and Alzheimer’s disease, analysts predict.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,326.11 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 1,375.84 (-3.6%), 50d 1,356.37 (-2.2%), 200d 1,154.68 (+14.8%); 50d above 200d
Momentum: RSI(14) 41.3 | MACD -11.535 vs signal 0.213 (histogram -11.748)
Returns: 1d +0.9% | 5d -1.6% | 1m -1.6% | 3m +15.2%
52-week range: 851.21 - 1,443.50 (now 80.2% of the way up)
Volatility: ATR(14) 33.51 (2.5% of price) | annualised 20d 23.0%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.18T
Valuation: trailing P/E 42.81 | forward P/E 26.06 | P/B 29.35 | PEG n/a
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
Price target: mean 1,531.43 (+15.5% vs last close), range 960.00 - 1,795.00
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

- [WMT vs. MELI: Which Retail Stock Offers Better Growth Prospects?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd926850449cb1ac104f69e86679&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fwmt-vs-meli-retail-stock-125600975.html&c=13111532848726079675&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Walmart's omnichannel strength and MercadoLibre's digital expansion offer distinct growth opportunities. How do earnings trends and valuations shape their prospects?
- [MELI Between $1377.59 Support and $1588.95 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd926850449cb1ac104f69e86679&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f149%2fResponsive_Playbooks_and_the_MELI_Inflection_122226103002_1797996603.html&c=12711755284157143595&mkt=en-us)  
  <sub>Stock Traders Daily, 19h ago</sub>  
  MELI is trading between long-term support at $1377.59 and resistance at $1588.95. Mixed signals across timeframes. Dec 22 analysis.
- [Can MELI Turn 93M Fintech Users Into Its Next Profit Engine?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd926850449cb1ac104f69e86679&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fAMZN%2fpressreleases%2f9397444%2fcan-meli-turn-93m-fintech-users-into-its-next-profit-engine%2f&c=4116631536551323791&mkt=en-us)  
  <sub>The Globe and Mail, 30h ago</sub>  
  MercadoLibre, Inc.'s MELI expanding fintech user base is creating opportunities to generate more revenues from existing customers. Its Mercado Pago platform reached 92.9 million monthly active users ...
- [MercadoLibre Inc (MELI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd926850449cb1ac104f69e86679&url=https%3a%2f%2fwww.fidelity.co.uk%2ffactsheet-data%2ffactsheet%2fUS58733R1023-mercadolibre-inc%2fkey-statistics&c=13397433692983812207&mkt=en-us)  
  <sub>Fidelity International, 13h ago</sub>  
  MercadoLibre is the largest e-commerce marketplace in Latin America, with more than 120 million unique active buyers and 1 million active sellers at the end of 2025. The company is roughly split ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,509.86 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 1,473.30 (+2.5%), 50d 1,569.33 (-3.8%), 200d 1,722.51 (-12.3%); 50d below 200d
Momentum: RSI(14) 52.8 | MACD -23.365 vs signal -36.013 (histogram 12.648)
Returns: 1d +1.4% | 5d +8.2% | 1m +11.4% | 3m -16.1%
52-week range: 1,355.00 - 2,295.00 (now 16.5% of the way up)
Volatility: ATR(14) 50.39 (3.3% of price) | annualised 20d 30.8%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 76.55B
Valuation: trailing P/E 40.17 | forward P/E 28.51 | P/B 9.33 | PEG n/a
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
Price target: mean 2,129.68 (+41.1% vs last close), range 1,600.00 - 2,700.00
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

- [Microsoft’s (MSFT) Sharp Surge Validates the Scale of AI Investments](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8474a24e278f950d683852f82f&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2fai%2farticles%2fmicrosoft-msft-sharp-surge-validates-164541743.html&c=2373797453883078876&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  Troy Asset Management, a London-based investment management company, released its Q3 2026 investor letter for “Trojan Global Income Fund”. A copy of the letter can be downloaded here. In the third ...
- [Is Microsoft Too Big A Part Of Your Savings?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8474a24e278f950d683852f82f&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fmicrosoft-too-big-part-savings-154013569.html&c=12742197998641953845&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  Will Microsoft stock recover? It has come back from every big fall so far, but for your money the more useful question is how much of it you can hold while you wait. If you had put $1 million into ...
- ['Unduly Burdensome Regulation': White House Orders Agencies to Police AI Using Existing Laws as Microsoft, OpenAI, Anthropic Seek Tougher Rules](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8474a24e278f950d683852f82f&url=https%3a%2f%2fwww.aol.com%2farticles%2funduly-burdensome-regulation-white-house-051038000.html&c=10499238200985991596&mkt=en-us)  
  <sub>AOL, 23h ago</sub>  
  The White House ordered federal agencies on Tuesday to police artificial intelligence using existing laws rather than new regulations, just as Democrats prepare to take control of Congress next month ...
- [Broadcom, Microsoft lead Wall Street's 2027 top tech picks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8474a24e278f950d683852f82f&url=https%3a%2f%2fwww.cnbc.com%2fvideo%2f2026%2f12%2f22%2fbroadcom-microsoft-lead-wall-streets-2027-top-tech-picks.html&c=16611206990253175514&mkt=en-us)  
  <sub>CNBC, 28h ago</sub>  
  CNBC's Dom Chu joins 'The Exchange' to discuss Wall Street's 2027 top tech picks. Got a confidential news tip? We want to hear from you. Sign up for free newsletters and get more CNBC delivered to ...
- [Microsoft Says ‘Taking Longer Than Anticipated’ To Fix Xbox Issue – Downdetector Shows Over 3,600 Reports At Peak In US](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8474a24e278f950d683852f82f&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fmicrosoft-says-taking-longer-than-anticipated-to-fix-xbox-issue-downdetector-shows-over-3-600-reports-at-peak-in-us%2fcNdhm1MRaIP&c=92883518899258672&mkt=en-us)  
  <sub>Stocktwits, 30h ago</sub>  
  Microsoft said players could experience difficulties signing into their Xbox profiles or be disconnected after logging in ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 458.86 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 459.59 (-0.2%), 50d 498.66 (-8.0%), 200d 449.89 (+2.0%); 50d above 200d
Momentum: RSI(14) 46.1 | MACD -15.418 vs signal -17.967 (histogram 2.548)
Returns: 1d +0.0% | 5d +8.7% | 1m -5.3% | 3m -8.3%
52-week range: 352.83 - 555.80 (now 52.2% of the way up)
Volatility: ATR(14) 14.53 (3.2% of price) | annualised 20d 38.0%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.41T
Valuation: trailing P/E 23.95 | forward P/E 18.96 | P/B 7.24 | PEG n/a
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
Price target: mean 635.32 (+38.5% vs last close), range 440.00 - 870.00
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

- [‘For Our Shareholders, It’s Gonna Turn Out Fantastic,’ Says Jensen Huang. NVDA Has Jumped 13% in a Week but Is Still Down 27% This Year](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8585134107b556833e4373d42a&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fshareholders-gonna-turn-fantastic-says-141759122.html&c=5940141233458016597&mkt=en-us)  
  <sub>Yahoo Finance, 8h ago</sub>  
  CEO Jensen Huang is pitching a plan to rent out AI computing, and he's framing it as a win for the company's owners. "For our shareholders, it's gonna turn out fantastic. Most importantly, for ...
- [Nvidia, SpaceX Reportedly Draw Closer To $250B Chip Deal - SPCX, NVDA Stocks Gain Premarket](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8585134107b556833e4373d42a&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fnvidia-spacex-reportedly-draw-closer-to-250-b-chip-deal-spcx-nvda-stocks-gain-premarket%2fcNdKNu3RaeK&c=2167629576874147479&mkt=en-us)  
  <sub>Stocktwits, 10h ago</sub>  
  According to a New York Times report, SpaceX’s purchases would represent more than a third of Nvidia’s projected annual sales of $700 billion.
- [Stock futures mixed ahead of key inflation data — NVDA, PLTR, ANT, CSCO in focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8585134107b556833e4373d42a&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fstock-futures-mixed-ahead-of-key-inflation-data-nvda-pltr-ant-csco-in-focus%2far-AA2kbYSr&c=18171354824470390017&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 11h ago</sub>  
  Brent crude and WTI futures dropped more than 3% after President Donald Trump ruled out plans to attack Iran, easing immediate concerns over Middle East supply disruptions.
- [Forget Nvidia. This Stock Could Surprise Investors in 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8585134107b556833e4373d42a&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fforget-nvidia-stock-could-surprise-134747057.html&c=6074245040563123739&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  While Nvidia slides, a quieter chip giant is winning over the biggest AI model builders with custom silicon. Wall Street already sees room to run, but one steep climb separates this stock from a much ...
- [Nvidia Premarket: NVDA Stock Edge Higher After Tuesday’s 4.6% Drop](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8585134107b556833e4373d42a&url=https%3a%2f%2fcoinpedia.org%2fcrypto-live-news%2fnvda-premarket-nvidia-shares-edge-higher-after-tuesdays-4-6-drop%2f&c=9913910097686442575&mkt=en-us)  
  <sub>Coinpedia, 11h ago</sub>  
  Nvidia (NVDA) shares traded at $135.20 in premarket trading on December 23, up 0.20% from the previous close of $134.93. The stock is showing a modest ...
- [Nvidia Is Falling Today. Is the Stock a Buy for 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8585134107b556833e4373d42a&url=https%3a%2f%2fwww.aol.com%2farticles%2fnvidia-falling-today-stock-buy-155002000.html&c=15034804910067289037&mkt=en-us)  
  <sub>AOL, 31h ago</sub>  
  Nvidia (NASDAQ:NVDA) stock is facing bearish pressure in Tuesday's daily session, trading down 4% as of 10:20 a.m. ET. Meanwhile, the S&P 500 was down 0.4%, and the Nasdaq Composite was off 1%. The ...
- [Nvidia Stock Falls 40% in Q4 as Inverse NVDA ETFs Surge Over 40%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8585134107b556833e4373d42a&url=https%3a%2f%2fcoinpaper.com%2f41113%2fnvidia-stock-falls-40-in-q4-as-inverse-nvda-et-fs-surge-over-40&c=242565664350410613&mkt=en-us)  
  <sub>coinpaper.com, 31h ago</sub>  
  Nvidia's fourth-quarter selloff has driven significant gains in inverse NVDA ETFs. Explore how these funds work and why their returns differ from stock losses.
- [Baird Leaves NVDA, MU Off 2027 Top Picks, Keeps GFS, STX, Says Report — Nvidia Chips In Iranian Drones Spark Debate](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8585134107b556833e4373d42a&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fbaird-leaves-nvda-mu-off-2027-top-picks-keeps-gfs-stx-says-report-nvidia-chips-in-iranian-drones-spark-debate%2fcNdKWofRaec&c=8405991406831650488&mkt=en-us)  
  <sub>Stocktwits, 15h ago</sub>  
  According to data from the CME FedWatch tool, markets are pricing in at least two rate hikes in 2027, with the probability of a 25-basis-point hike in January at 83.8%. “All this takes us in the ...
- [Michael Burry Ditched His NVIDIA Calls in Less Than a Week. Today It’s Sliding 4% as Congress Sends China Chip Curbs to Trump](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8585134107b556833e4373d42a&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f22%2fmichael-burry-ditched-his-nvidia-calls-in-less-than-a-week-today-its-sliding-4-as-congress-sends-china-chip-curbs-to-trump%2f&c=2686996902503183118&mkt=en-us)  
  <sub>24/7 Wall St., 30h ago</sub>  
  Michael Burry, the investor famous for shorting the housing market before the financial crisis, has walked away from NVIDIA (NASDAQ:NVDA | NVDA Price Prediction) entirely as Washington tightens the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 135.81 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 138.73 (-2.1%), 50d 170.57 (-20.4%), 200d 198.51 (-31.6%); 50d below 200d
Momentum: RSI(14) 43.0 | MACD -9.829 vs signal -12.809 (histogram 2.980)
Returns: 1d -4.0% | 5d +13.9% | 1m +8.2% | 3m -39.8%
52-week range: 119.22 - 239.24 (now 13.8% of the way up)
Volatility: ATR(14) 9.09 (6.7% of price) | annualised 20d 71.0%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.26T
Valuation: trailing P/E 15.30 | forward P/E 8.18 | P/B 12.26 | PEG n/a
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
Price target: mean 231.21 (+70.2% vs last close), range 135.00 - 350.00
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

- [Novo Nordisk: Structural Deep Value Uncorrelated To AI Credit Risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8c358a4d5099c4400223bbfecd&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979706-novo-nordisk-structural-deep-value-uncorrelated-to-ai-credit-risk&c=5500324515783955884&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  The bull case for Novo Nordisk: underpenetrated obesity treatment and pipeline launches support growth amid patent and pricing pressure.
- [2 beaten-down stocks that could bounce back in 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8c358a4d5099c4400223bbfecd&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2f2-beaten-down-stocks-that-could-bounce-back-in-2027%2far-AA2k98lJ&c=2621369790520713871&mkt=en-us)  
  <sub>The Motley Fool on MSN, 25h ago</sub>  
  Novo Nordisk and Axsome are each down more than 20% this year, but catalysts in 2027 could turn them around.
- [Novo Nordisk stock rises while oversold Stoch RSI hints at selling exhaustion](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8c358a4d5099c4400223bbfecd&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4824577-novo-nordisk-up-1-74percent-at%2f&c=9751128617833377528&mkt=en-us)  
  <sub>tradersunion, 32h ago</sub>  
  Novo Nordisk stock rises 1.74% today to $38.81. Technicals show resistance ahead and weak momentum on multiple timeframes.
- [Novo Nordisk, Almonty and Rheinmetall: Three fallen angels to keep on your radar in 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8c358a4d5099c4400223bbfecd&url=https%3a%2f%2fwww.msn.com%2fen-ca%2fnews%2fother%2fnovo-nordisk-almonty-and-rheinmetall-three-fallen-angels-to-keep-on-your-radar-in-2027%2far-AA2kavFt&c=18054921180314161822&mkt=en-us)  
  <sub>Stockhouse on MSN, 18h ago</sub>  
  Forecast Up, Price Targets Down Over the longer term, Novo Nordisk has been hit hardest. When everyone was talking about weight-loss injections in 2024, the Danish pharmaceutical group’s shares ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.32 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 40.39 (-2.7%), 50d 39.98 (-1.7%), 200d 42.57 (-7.6%); 50d below 200d
Momentum: RSI(14) 45.8 | MACD -0.340 vs signal -0.094 (histogram -0.246)
Returns: 1d +3.1% | 5d -1.4% | 1m +4.0% | 3m +3.0%
52-week range: 35.29 - 63.98 (now 14.0% of the way up)
Volatility: ATR(14) 1.04 (2.6% of price) | annualised 20d 29.4%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 173.12B
Valuation: trailing P/E 9.95 | forward P/E 11.19 | P/B 5.30 | PEG n/a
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
Price target: mean 44.79 (+13.9% vs last close), range 38.28 - 62.21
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

- [Procter & Gamble and Colgate-Palmolive are top sector picks at UBS](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd938bdf4e8180cdd73414c6bcae&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fprocter-gamble-and-colgate-palmolive-are-top-sector-picks-at-ubs%2far-AA2k8uxA&c=8796613792316079429&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 31h ago</sub>  
  Procter & Gamble Company (PG) and Colgate-Palmolive Company (CL) made UBS' list of top consumer staples stock picks for 2027. UBS Peter Grom and his team are convinced Procter & Gamble (PG) represents ...
- [SBI Securities' stock picks for 2027 include Syrma SGS, Amber and PG Electroplast](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd938bdf4e8180cdd73414c6bcae&url=https%3a%2f%2fwww.cnbctv18.com%2fmarket%2fsbi-securities-top-stock-picks-for-2027-syrma-sgs-amber-and-pg-electroplast-20059661.htm&c=378770358588438736&mkt=en-us)  
  <sub>CNBCTV18, 12h ago</sub>  
  Sunny Agrawal, Head Fundamental Research-Retail Desk at SBI Securities discusses opportunities in EMS, renewable energy and cybersecurity, while flagging expensive valuations in stocks such as Laurus ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 175.14 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 173.89 (+0.7%), 50d 167.87 (+4.3%), 200d 151.69 (+15.5%); 50d above 200d
Momentum: RSI(14) 59.9 | MACD 1.658 vs signal 2.208 (histogram -0.549)
Returns: 1d +1.2% | 5d +1.9% | 1m +3.4% | 3m +18.8%
52-week range: 138.04 - 177.08 (now 95.0% of the way up)
Volatility: ATR(14) 2.73 (1.6% of price) | annualised 20d 13.0%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 405.94B
Valuation: trailing P/E 26.26 | forward P/E 23.54 | P/B 7.47 | PEG n/a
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
Price target: mean 181.39 (+3.6% vs last close), range 151.00 - 205.00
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

- [Royal Bank of Canada stock: RBC files covered-bond registration](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd89bbfd4e43b08276c44b106018&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2froyal-bank-of-canada-stock-rbc-files-covered-bond-registration%2f70697336&c=2135637596585611974&mkt=en-us)  
  <sub>Ad Hoc News, 8h ago</sub>  
  Royal Bank of Canada stock is in focus after the bank filed a Form F-N with the U.S. Securities and Exchange Commission on Tuesday, December 22. The SEC filing states that RBC Covered Bond Guarantor ...
- [Royal Bank of Canada stock outlook: Range-bound trading persists as immediate support holds](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd89bbfd4e43b08276c44b106018&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4824583-royal-bank-of-canada-slips%2f&c=14546618876826073051&mkt=en-us)  
  <sub>tradersunion, 32h ago</sub>  
  Royal Bank of Canada stock trades at C$258 today, down 0.39%. Price stays below key averages amid low volatility.
- [Royal Bank of Canada](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd89bbfd4e43b08276c44b106018&url=https%3a%2f%2fmarkets.financialcontent.com%2fstartribune%2fquote%2fny%3ary&c=17694635556520958713&mkt=en-us)  
  <sub>markets.financialcontent, 26h ago</sub>  
  Yes. Royal Bank of Canada is publicly traded on the New York Stock Exchange. What exchange does Royal Bank of Canada trade on? Royal Bank of Canada trades on the New York Stock Exchange. What is the ...
- [Royal Bank of Canada stock rises Tuesday, outperforms market](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd89bbfd4e43b08276c44b106018&url=https%3a%2f%2fwww.marketwatch.com%2fdata-news%2froyal-bank-of-canada-stock-rises-tuesday-outperforms-market-f43ae43e-bfef45af357a&c=8041960445339938523&mkt=en-us)  
  <sub>MarketWatch, 25h ago</sub>  
  Royal Bank of Canada closed 15.2% below its 52-week high of C$306.38, which the company reached on July 16th. Supported by world-class markets data from Dow Jones and FactSet, and partnering with ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 181.39 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 184.32 (-1.6%), 50d 193.46 (-6.2%), 200d 193.13 (-6.1%); 50d above 200d
Momentum: RSI(14) 40.0 | MACD -4.225 vs signal -4.266 (histogram 0.041)
Returns: 1d +0.8% | 5d +2.2% | 1m -1.1% | 3m -9.1%
52-week range: 157.85 - 217.87 (now 39.2% of the way up)
Volatility: ATR(14) 3.29 (1.8% of price) | annualised 20d 18.7%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 249.57B
Valuation: trailing P/E 15.86 | forward P/E 14.24 | P/B 2.63 | PEG n/a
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
Price target: mean 201.15 (+10.9% vs last close), range 180.68 - 221.33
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

- [Teva- Pharmaceutical Industries Ltd](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8e3945457a888b975e0dab54d4&url=https%3a%2f%2f247wallst.com%2fcompanies%2fteva%2fprice-prediction%2f&c=794072516609112509&mkt=en-us)  
  <sub>24/7 Wall St, 26h ago</sub>  
  Looking ahead to 2030, our model projects TEVA could trade at an average price of $73.74, with a potential range between $55.30 and $92.17. This represents a potential 85.7% return from today’s price.
- [以色列股市ETF前十大重仓股占比53.7554%，第一大重仓股为Teva Pharmaceutical Industries Limited ORD](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd8e3945457a888b975e0dab54d4&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fetfzcg%2f2026-12-23%2fdoc-inkfamyv6789823.shtml&c=1475912309846342847&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  数据显示，以色列股市ETF前十大重仓股合计占基金资产的53.7554%。 其中，第一大重仓股为Teva Pharmaceutical Industries Limited ORD，持仓占比11.9988%；第二大重仓股为Bank Leumi Le Israel BM ORD，占比8.4568%；第三大重仓股为Bank Hapoalim B.M. ORD，占比7.5061%。 此外，前十大重仓股还包 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.17 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 39.37 (+4.6%), 50d 40.58 (+1.5%), 200d 35.86 (+14.8%); 50d above 200d
Momentum: RSI(14) 58.4 | MACD -0.224 vs signal -0.480 (histogram 0.256)
Returns: 1d +3.7% | 5d +5.7% | 1m +4.9% | 3m +5.5%
52-week range: 28.35 - 44.50 (now 79.4% of the way up)
Volatility: ATR(14) 1.29 (3.1% of price) | annualised 20d 29.7%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 48.04B
Valuation: trailing P/E 93.57 | forward P/E 13.19 | P/B 6.02 | PEG n/a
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
Price target: mean 50.54 (+22.8% vs last close), range 42.12 - 57.00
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

- [Toyota Motor Corporation (TM) Gains As Market Dips: What You Should Know](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd91959c4a1bae6e260137a5049d&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2ftoyota-motor-corporation-tm-gains-215004026.html&c=10809032654720437417&mkt=en-us)  
  <sub>Yahoo Finance, 25h ago</sub>  
  In the latest trading session, Toyota Motor Corporation (TM) closed at $221.12, marking a +1.64% move from the previous day.
- [TM Stock’s Recent Price Correction Offers Compelling Entry Point](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd91959c4a1bae6e260137a5049d&url=https%3a%2f%2fwww.businesstoday.com.my%2f2026%2f12%2f23%2ftm-stocks-recent-price-correction-offers-compelling-entry-point%2f&c=15851432061486100644&mkt=en-us)  
  <sub>BusinessToday, 23h ago</sub>  
  Hong Leong Investment Bank (HLIB) sees an attractive buying opportunity in Telekom Malaysia Bhd (TM) following the stock's recent price correction, supported by the group's expanding data centre ...
- [Corton Capital Inc. Announces Estimated 2026 Year-End Reinvested Distribution for Corton Theta(TM) Alpha Fund](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd91959c4a1bae6e260137a5049d&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fcorton-capital-inc-announces-estimated-020300665.html&c=6218927573489666598&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  Corton Capital Inc. ("Corton") today announces an estimated year-end non-cash reinvested distribution for the Class ETF Units of the Corton Theta™ Alpha Fund (the "Fund"), which trade on the Toronto ...
- [Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd91959c4a1bae6e260137a5049d&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2ftm-stock&c=6334363446814354662&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares) stock price, chart, historical prices and key figures from Markets Insider.
- [Mitsui Sumitomo Insurance to sell ¥165.2bn of Toyota stock in buyback](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd91959c4a1bae6e260137a5049d&url=https%3a%2f%2ftokyobrief.com%2farticles%2fmitsui-sumitomo-insurance-toyota-buyback-sale&c=12877507057973045685&mkt=en-us)  
  <sub>tokyobrief, 27h ago</sub>  
  Mitsui Sumitomo Insurance puts its gain from Toyota's buyback at ¥147.5bn in company-only accounts, but the gain will not pass through consolidated net profit.
- [Mitsui Sumitomo sells Toyota stake in cross-shareholding exit](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd91959c4a1bae6e260137a5049d&url=https%3a%2f%2fwww.insurancebusinessmag.com%2fasia%2fnews%2fbreaking-news%2fmitsui-sumitomo-sells-toyota-stake-in-crossshareholding-exit-601832.aspx&c=5494393744265281477&mkt=en-us)  
  <sub>Insurance Business America, 31h ago</sub>  
  Japan’s non-life insurers are unwinding strategic equity ties – and the freed capital is heading overseas as regulatory reform opens the door for brokers ...
- [Toyota Sets 2027 Global Production Target at 10 Million Cars](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd91959c4a1bae6e260137a5049d&url=https%3a%2f%2fwww.bloomberg.com%2fnews%2farticles%2f2026-12-23%2ftoyota-sets-2027-production-target-at-10-million-cars-globally&c=13042938203382735413&mkt=en-us)  
  <sub>Bloomberg, 19h ago</sub>  
  Toyota Motor Corp. is targeting global output of 10 million cars next year, capitalizing on growing demand for hybrid and electric vehicles in North America and China as popularity wanes for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 223.22 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 211.63 (+5.5%), 50d 206.34 (+8.2%), 200d 194.56 (+14.7%); 50d above 200d
Momentum: RSI(14) 64.9 | MACD 1.509 vs signal 1.110 (histogram 0.399)
Returns: 1d +2.6% | 5d +6.8% | 1m +7.6% | 3m +17.3%
52-week range: 166.50 - 248.29 (now 69.3% of the way up)
Volatility: ATR(14) 4.65 (2.1% of price) | annualised 20d 31.8%
Volume: 0.19x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 261.90B
Valuation: trailing P/E 10.01 | forward P/E 14.15 | P/B 17.77 | PEG n/a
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

- [We Told You to Sell Exxon. The Stock Kept Climbing. Buy, Sell or Hold Now?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd94a2ea4cfdb1058b1b41192bc2&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2ftold-sell-exxon-stock-kept-130754279.html&c=4684689668940439606&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Our Sell call on Exxon ran into a Strait of Hormuz shock that nobody priced in, and the stock rewarded everyone who ignored us. Now crude is sliding and analysts are trimming forecasts, so what should ...
- [What's going on with ExxonMobil stock Tuesday?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd94a2ea4cfdb1058b1b41192bc2&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fwhat-s-going-on-with-exxonmobil-stock-tuesday%2far-AA2k93xf&c=10822434643741699683&mkt=en-us)  
  <sub>Benzinga on MSN, 31h ago</sub>  
  ExxonMobil Holdings Corp. (NYSE:XOM) stock rose about 2% Tuesday as investors rotated into energy stocks amid a broader market sell-off. The oil and gas giant outperformed the broader market, with the ...
- [Exxon Mobil (XOM) share price](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd94a2ea4cfdb1058b1b41192bc2&url=https%3a%2f%2feconomictimes.indiatimes.com%2fmarkets%2fus-stocks%2fexxonmobil-holdings-corporation%2fxom&c=7725295780730614059&mkt=en-us)  
  <sub>The Economic Times, 16h ago</sub>  
  Exxon Mobil Corporation, stylized as ExxonMobil, is an American multinational oil and gas corporation headquartered in Irving, Texas. It is the largest direct descendant of John D. Rockefeller's ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 158.63 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 157.62 (+0.6%), 50d 166.68 (-4.8%), 200d 157.59 (+0.7%); 50d above 200d
Momentum: RSI(14) 49.4 | MACD -3.263 vs signal -3.562 (histogram 0.299)
Returns: 1d +1.8% | 5d +8.2% | 1m -0.8% | 3m -1.6%
52-week range: 118.15 - 187.25 (now 58.6% of the way up)
Volatility: ATR(14) 3.54 (2.2% of price) | annualised 20d 28.6%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 647.11B
Valuation: trailing P/E 16.04 | forward P/E 13.02 | P/B 2.43 | PEG n/a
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
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.63 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 26.26 (-2.4%), 50d 26.72 (-4.1%), 200d 27.44 (-6.6%); 50d below 200d
Momentum: RSI(14) 34.1 | MACD -0.238 vs signal -0.213 (histogram -0.025)
Returns: 1d -0.6% | 5d -1.3% | 1m -2.0% | 3m -10.2%
52-week range: 25.44 - 29.49 (now 4.7% of the way up)
Volatility: ATR(14) 0.25 (1.0% of price) | annualised 20d 12.1%
Volume: 0.01x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 27.60M | fund size: 707.39M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming DBA)

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [DBC - Invesco DB Commodity Index Tracking Fund ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddaeb76942b28b0cc327b073b784&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fDBC%2fdividends%2fdividend-growth&c=12110796109242175452&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [商品指数ETF-PowerShares DB收涨0.67%，成交额3033.32万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddaeb76942b28b0cc327b073b784&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafsx6902551.shtml&c=16333778194446629941&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，商品指数ETF-PowerShares DB（DBC）收涨0.67%，报28.65美元，成交额3033.32万美元，市值14.6亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.25 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 29.22 (-3.3%), 50d 30.93 (-8.7%), 200d 30.19 (-6.4%); 50d above 200d
Momentum: RSI(14) 33.1 | MACD -0.595 vs signal -0.608 (histogram 0.013)
Returns: 1d -0.7% | 5d -0.5% | 1m -3.6% | 3m -14.1%
52-week range: 22.36 - 34.10 (now 50.2% of the way up)
Volatility: ATR(14) 0.43 (1.5% of price) | annualised 20d 18.8%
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
Share count change: 1 week: -2.2% (-34.38M) over 7d | 1 month: -16.0% (-295.99M) over 32d | 3 months: +0.0% (422.72K) over 90d
Shares outstanding: 55.15M | fund size: 1.56B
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
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.92 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 90.14 (-0.2%), 50d 90.95 (-1.1%), 200d 93.85 (-4.2%); 50d below 200d
Momentum: RSI(14) 42.6 | MACD -0.320 vs signal -0.341 (histogram 0.021)
Returns: 1d +0.3% | 5d -0.1% | 1m +0.0% | 3m -3.0%
52-week range: 89.69 - 97.74 (now 2.9% of the way up)
Volatility: ATR(14) 0.36 (0.4% of price) | annualised 20d 5.4%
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
Share count change: 1 week: +0.1% (16.55M) over 7d | 1 month: -0.5% (-64.27M) over 32d | 3 months: -6.4% (-919.91M) over 90d
Shares outstanding: 149.29M | fund size: 13.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 4 headline(s), none naming EMB)

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [HYGM - Amplify HYG High Yield 10% Target Income ETF Dividend History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddab88f24c84bacfc259b896b15d&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fHYGM%2fdividends%2fhistory&c=16425976477863512748&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [iShares iBoxx $ High Yield Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddab88f24c84bacfc259b896b15d&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-high-yield-corporate-bond-etf-us4642885135&c=11187015671166576047&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live iShares iBoxx $ High Yield Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [债券指数ETF-iShares iBoxx高收益公司债开盘下跌0.08%，报76.10美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddab88f24c84bacfc259b896b15d&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-22%2fdetail-inkezqvq0849236.d.html%3fvt%3d4&c=9063050095581313899&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  债券指数ETF-iShares iBoxx高收益公司债（HYG）周二美股开盘下跌0.08%，报76.10美元。债券指数ETF-iShares iBoxx高收益公司债当前市值约为179.72亿美元。此前一个交易日，债券指数ETF-iShares iBoxx高收益 ...
- [债券指数ETF-iShares iBoxx高收益公司债收跌0.05%，成交额15.76亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddab88f24c84bacfc259b896b15d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth0687500.shtml&c=10078840998674444258&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，债券指数ETF-iShares iBoxx高收益公司债（HYG）收跌0.05%，报76.12美元，成交额15.76亿美元，市值184.9亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.11 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 76.25 (-0.2%), 50d 76.73 (-0.8%), 200d 78.77 (-3.4%); 50d below 200d
Momentum: RSI(14) 41.9 | MACD -0.197 vs signal -0.225 (histogram 0.028)
Returns: 1d -0.1% | 5d +0.1% | 1m -0.3% | 3m -2.5%
52-week range: 75.95 - 81.18 (now 3.2% of the way up)
Volatility: ATR(14) 0.25 (0.3% of price) | annualised 20d 3.4%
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
Share count change: 1 week: -0.1% (-20.63M) over 7d | 1 month: -1.3% (-231.07M) over 32d | 3 months: +10.9% (1.71B) over 90d
Shares outstanding: 228.38M | fund size: 17.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Answers To 3 Key Questions About Yields, The Fed, And AI Debt](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda43c2045dead5b38faafa46124&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979882-answers-to-3-key-questions-about-yields-fed-ai-debt&c=1623113977484709751&mkt=en-us)  
  <sub>Seeking Alpha, 14h ago</sub>  
  Are Treasury yields at an inflection point? What’s next for the Fed? Is the surge in AI-related debt creating bond market opportunities or risks? These are 3 questions our clients are asking ...
- [债券指数ETF-iShares Barclays 7-10年收涨0.04%，成交额5.14亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda43c2045dead5b38faafa46124&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth1613058.shtml&c=7281545035760417467&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，债券指数ETF-iShares Barclays 7-10年（IEF）收涨0.04%，报90.76美元，成交额5.14亿美元，市值452.71亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.69 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 91.25 (-0.6%), 50d 91.03 (-0.4%), 200d 92.91 (-2.4%); 50d below 200d
Momentum: RSI(14) 43.4 | MACD 0.018 vs signal 0.105 (histogram -0.086)
Returns: 1d -0.0% | 5d -1.6% | 1m -1.0% | 3m +0.6%
52-week range: 88.92 - 97.99 (now 19.5% of the way up)
Volatility: ATR(14) 0.43 (0.5% of price) | annualised 20d 6.7%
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
Share count change: 1 week: +1.0% (430.97M) over 7d | 1 month: +4.3% (1.88B) over 32d | 3 months: +9.0% (3.73B) over 90d
Shares outstanding: 500.11M | fund size: 45.36B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 266.38 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 268.59 (-0.8%), 50d 272.63 (-2.3%), 200d 280.24 (-4.9%); 50d below 200d
Momentum: RSI(14) 46.7 | MACD -2.605 vs signal -2.770 (histogram 0.166)
Returns: 1d -0.5% | 5d +3.8% | 1m +3.8% | 3m -5.5%
52-week range: 239.61 - 305.09 (now 40.9% of the way up)
Volatility: ATR(14) 4.68 (1.8% of price) | annualised 20d 19.5%
Volume: 0.04x the 20-day average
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
Weighted price target: +13.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 281.05M | fund size: 74.87B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 9 headline(s), none naming IWM)

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ Investment Grade Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddaa4719496a898f96378647fc7a&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-investment-grade-corporate-bond-etf-us4642872422&c=7135113393734162226&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live iShares iBoxx $ Investment Grade Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Amplify LQD Investment Grade 12% Target Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddaa4719496a898f96378647fc7a&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2famplify-lqd-investment-grade-12percent-target-income-etf-us0321083265&c=15589836093763450372&mkt=en-us)  
  <sub>Insider, 28h ago</sub>  
  Live Amplify LQD Investment Grade 12% Target Income ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares Inflation Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddaa4719496a898f96378647fc7a&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDI%3aASE&c=12206206231932164450&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [iShares Interest Rate Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddaa4719496a898f96378647fc7a&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDH%3aPCQ%3aUSD&c=12530598095093284228&mkt=en-us)  
  <sub>Financial Times, 26h ago</sub>  
  The investment seeks to track the investment results of the BlackRock Interest Rate Hedged Corporate Bond Index. The index is designed to minimize the interest-rate risk exposure of a portfolio ...
- [债券指数ETF-iShares iBoxx投资级公司债收跌0.05%，成交额24.43亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddaa4719496a898f96378647fc7a&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfaftp1237783.shtml&c=13225870571446424737&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，债券指数ETF-iShares iBoxx投资级公司债（LQD）收跌0.05%，报102.92美元，成交额24.43亿美元，市值351.06亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 102.93 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 103.50 (-0.5%), 50d 103.58 (-0.6%), 200d 106.36 (-3.2%); 50d below 200d
Momentum: RSI(14) 40.8 | MACD -0.092 vs signal -0.031 (histogram -0.060)
Returns: 1d -0.0% | 5d -1.1% | 1m -0.7% | 3m -0.9%
52-week range: 101.83 - 111.72 (now 11.2% of the way up)
Volatility: ATR(14) 0.45 (0.4% of price) | annualised 20d 5.2%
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
Direction: money coming in (1 month)
Share count change: 1 week: +0.7% (232.47M) over 7d | 1 month: +4.6% (1.47B) over 32d | 3 months: +6.4% (2.00B) over 90d
Shares outstanding: 324.51M | fund size: 33.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The hidden risk in owning an S&P 500 ETF right now](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd956b574e869d8857711f37da69&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fthe-hidden-risk-in-owning-an-s-p-500-etf-right-now%2far-AA2kcGmz&c=15217777095283616567&mkt=en-us)  
  <sub>The Motley Fool on MSN, 9h ago</sub>  
  Big tech dominates the top holdings within S&P 500 ETFs, but there's a way to work around that.
- [Invesco S&P 500 Equal Weight ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd956b574e869d8857711f37da69&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2finvesco-sp-500-equal-weight-etf-us46137v3574&c=5894999161258811497&mkt=en-us)  
  <sub>Insider, 14h ago</sub>  
  Live Invesco S&P 500 Equal Weight ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Own an S&P 500 Index Fund? Nvidia Stock Alone Was More Than Half of Your Loss on Dec. 22](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd956b574e869d8857711f37da69&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fown-p-500-index-fund-120720580.html&c=18364936727340915674&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  Your index fund holds hundreds of companies, yet one December selloff barely felt diversified. While most stocks quietly rose, a handful of chip names dragged the market down, and a vote in Washington ...
- [Tuesday’s Charts – Semiconductors Give Back Their 50-DMA as Oil Has Its Highest Settle Since December 2](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd956b574e869d8857711f37da69&url=https%3a%2f%2fpro.thestreet.com%2fmarket-commentary%2ftuesdays-charts-semiconductors-give-back-their-50-dma-as-oil-has-its-highest-settle-since-december-2&c=12213524459519501090&mkt=en-us)  
  <sub>TheStreet Pro, 23h ago</sub>  
  The Nasdaq Composite, Nasdaq-100 and SOX all closed back below their 50-DMAs, while the equal-weighted S&P 500 barely slipped and its MACD turned up. Oil had its highest settle since December 2, gold ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 215.18 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 215.30 (-0.1%), 50d 216.31 (-0.5%), 200d 210.56 (+2.2%); 50d above 200d
Momentum: RSI(14) 50.6 | MACD -0.956 vs signal -0.971 (histogram 0.014)
Returns: 1d +0.2% | 5d +3.7% | 1m +3.7% | 3m +1.8%
52-week range: 188.07 - 223.33 (now 76.9% of the way up)
Volatility: ATR(14) 2.97 (1.4% of price) | annualised 20d 15.8%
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
Share count change: 1 week: -1.1% (-1.18B) over 7d | 1 month: +2.7% (2.79B) over 32d | 3 months: +3.0% (3.05B) over 90d
Shares outstanding: 488.42M | fund size: 105.10B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares 1-3 Year Treasury Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda2fdd74751b8d46c815a8e7452&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-1-3-year-treasury-bond-etf-us4642874576&c=10462755531876775137&mkt=en-us)  
  <sub>Insider, 28h ago</sub>  
  Live iShares 1-3 Year Treasury Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [债券指数ETF-iShares Barclays 1-3年国收涨0.02%，成交额3.96亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda2fdd74751b8d46c815a8e7452&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafsx6872148.shtml&c=4485179932211021688&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，债券指数ETF-iShares Barclays 1-3年国（SHY）收涨0.02%，报81.07美元，成交额3.96亿美元，市值265.26亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.06 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 81.32 (-0.3%), 50d 81.37 (-0.4%), 200d 81.84 (-0.9%); 50d below 200d
Momentum: RSI(14) 37.1 | MACD -0.055 vs signal -0.025 (histogram -0.030)
Returns: 1d +0.0% | 5d -0.5% | 1m -0.7% | 3m -0.1%
52-week range: 81.05 - 83.18 (now 0.5% of the way up)
Volatility: ATR(14) 0.12 (0.2% of price) | annualised 20d 2.4%
Volume: 0.05x the 20-day average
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
Share count change: 1 week: +0.1% (38.06M) over 7d | 1 month: -1.4% (-381.98M) over 32d | 3 months: +4.3% (1.10B) over 90d
Shares outstanding: 332.45M | fund size: 26.95B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [SPDR Barclays 1-10 year TIPS ETF declares monthly distribution of $0.0563](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda843244c7ab3083bb41e5eb6b8&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fspdr-barclays-1-10-year-tips-etf-declares-monthly-distribution-of-0-0563%2far-AA2k8E1L&c=1824849162362478445&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 30h ago</sub>  
  Day SEC Yield of 2.66% as of Dec. 18. Payable Dec 28; for shareholders of record Dec 22; ex-div Dec 22. More on SPDR Bloomberg 1-10 Year TIPS ETF Vanguard sees room for fewer 2027 rate hikes than the ...
- [SPDR portfolio TIPS ETF declares monthly distribution of $0.0686](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda843244c7ab3083bb41e5eb6b8&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fspdr-portfolio-tips-etf-declares-monthly-distribution-of-00686%2far-AA2k8TsP&c=11190617745512107651&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 30h ago</sub>  
  Day SEC Yield of 2.76% as of Dec. 18. Payable Dec 28; for shareholders of record Dec 22; ex-div Dec 22. More on SPDR Portfolio TIPS ETF Vanguard sees room for fewer 2027 rate hikes than the Fed ...
- [State Street SPDR Portfolio TIPS Index ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda843244c7ab3083bb41e5eb6b8&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-spdr-portfolio-tips-index-etf-us78464a6560&c=8679476136650955556&mkt=en-us)  
  <sub>Business Insider, 9h ago</sub>  
  Latest quote: 24.36 0.00 (0.00%) No data available Try again later Snapshot Updated Dec 23, 2026 08:35:01 AM ET Historical Prices No data available Try again later ...
- [Amundi US TIPS UCITS ETF Dist](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda843244c7ab3083bb41e5eb6b8&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dTIPU%3aLSE%3aUSD&c=16255392730008745537&mkt=en-us)  
  <sub>Financial Times, 30h ago</sub>  
  The investment objective of the sub fund is to reflect the performance of the Barclays US Government Inflation-Linked Bond Index (the “Benchmark Index”) denominated in US Dollars, in order to offer an ...
- [PIMCO 15+ Year U.S. TIPS Index Exchange-Traded Fund](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda843244c7ab3083bb41e5eb6b8&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fpimco-15-year-us-tips-index-exchange-traded-fund-us72201r3049&c=13138878103676909192&mkt=en-us)  
  <sub>Insider, 24h ago</sub>  
  Live PIMCO 15+ Year U.S. TIPS Index Exchange-Traded Fund price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.08 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 104.72 (-0.6%), 50d 105.27 (-1.1%), 200d 107.82 (-3.5%); 50d below 200d
Momentum: RSI(14) 37.4 | MACD -0.250 vs signal -0.205 (histogram -0.044)
Returns: 1d +0.0% | 5d -0.9% | 1m -1.6% | 3m -0.7%
52-week range: 103.90 - 111.88 (now 2.3% of the way up)
Volatility: ATR(14) 0.34 (0.3% of price) | annualised 20d 5.7%
Volume: 0.05x the 20-day average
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
Share count change: 1 week: +0.6% (81.15M) over 7d | 1 month: -1.9% (-280.50M) over 32d | 3 months: -3.7% (-548.63M) over 90d
Shares outstanding: 136.84M | fund size: 14.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Amplify TLT U.S. Treasury 12% Option Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda64bb843bcaa0057cec550d944&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2famplify-tlt-us-treasury-12percent-option-income-etf-us0321085161&c=9348989439065450400&mkt=en-us)  
  <sub>Business Insider, 25h ago</sub>  
  Amplify TLT U.S. Treasury 12% Option Income ETF price chart Latest quote: 19.05-0.04 (-0.21%) No data available Try again later Snapshot Updated Dec 22, 2026 04:48:12 PM ET Historical Prices No data ...
- [Quotes iShares 20+ Year Treasury Bond ETF - USD](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda64bb843bcaa0057cec550d944&url=https%3a%2f%2fwww.marketscreener.com%2fquote%2fetf%2fISHARES-20-YEAR-TREASURY--44486351%2fquotes%2f&c=9898631437963801628&mkt=en-us)  
  <sub>MarketScreener, 29h ago</sub>  
  Annual variations ... Stock Market ETF TLT ETF Quotes iShares 20+ Year Treasury Bond ETF - USD ...
- [The 10-Year Treasury Yield Is Back Above 5%, Impacting Equities Hard](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda64bb843bcaa0057cec550d944&url=https%3a%2f%2fseekingalpha.com%2finstablog%2f910351-robert-p-balan%2f6375078-the-10-year-treasury-yield-is-back-above-5-percent-impacting-equities-hard&c=5646794226110393362&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Monday's 5.02% close meets our TMV hedge rule, but oil and inflation pricing are not confirming a lasting rise – our TMV equity short hedge ...
- [债券20+美公债指数ETF-iShares Barcla收跌0.12%，成交额16.31亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdda64bb843bcaa0057cec550d944&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafsx6869429.shtml&c=4799485985621541279&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，债券20+美公债指数ETF-iShares Barcla（TLT）收跌0.12%，报79.88美元，成交额16.31亿美元，市值521.46亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 79.92 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 80.96 (-1.3%), 50d 80.82 (-1.1%), 200d 83.26 (-4.0%); 50d below 200d
Momentum: RSI(14) 41.8 | MACD -0.053 vs signal 0.103 (histogram -0.155)
Returns: 1d -0.1% | 5d -2.9% | 1m -1.9% | 3m -0.7%
52-week range: 77.11 - 90.82 (now 20.5% of the way up)
Volatility: ATR(14) 0.71 (0.9% of price) | annualised 20d 12.2%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 109.70M | fund size: 8.77B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The U.S. Dollar Is Finally a Must-Watch Asset For Traders Again: 4 ETFs for 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddb3debe42edb858cf942ec6508a&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcurrencies%2farticles%2fu-dollar-finally-must-watch-194232395.html&c=158394051200290154&mkt=en-us)  
  <sub>Yahoo Finance, 27h ago</sub>  
  Start with the tape. The U.S. Dollar Index ($DXY) traded above 106 this week, its highest level since March 2025, up roughly 8% for 2026 after falling about 9% in 2025. December is historically a weak ...
- [美元ETF-PowerShares DB收跌0.03%，成交额4617.57万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddb3debe42edb858cf942ec6508a&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfamze0609499.shtml&c=6985139572873829378&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，美元ETF-PowerShares DB（UUP）收跌0.03%，报29.68美元，成交额4617.57万美元，市值5.82亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.78 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 30.02 (-0.8%), 50d 29.51 (+0.9%), 200d 28.40 (+4.9%); 50d above 200d
Momentum: RSI(14) 47.5 | MACD 0.173 vs signal 0.233 (histogram -0.060)
Returns: 1d +0.3% | 5d -1.6% | 1m +0.5% | 3m +3.9%
52-week range: 26.47 - 30.50 (now 82.1% of the way up)
Volatility: ATR(14) 0.19 (0.6% of price) | annualised 20d 11.9%
Volume: 0.07x the 20-day average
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
Share count change: 1 week: -0.2% (-787.03K) over 7d | 1 month: -1.4% (-6.54M) over 32d | 3 months: +52.5% (164.27M) over 90d
Shares outstanding: 16.02M | fund size: 476.94M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Is WisdomTree Europe SmallCap Dividend ETF (DFE) a Strong ETF Right Now?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd9d8b574c5cb67f04fb76162d3b&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fis-wisdomtree-europe-smallcap-dividend-etf-dfe-a-strong-etf-right-now-2612%2f&c=15875414214810609607&mkt=en-us)  
  <sub>ainvest, 10h ago</sub>  
  Year-to-date, the WisdomTree Europe SmallCap Dividend ETF has added roughly 4.21% so far, and is up roughly 5.66% over the last 12 months (as of 12/23/2026). DFE has traded between $69.06 $78.19 in ...
- [欧洲ETF-Vanguard MSCI开盘上涨0.20%，报83.71美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd9d8b574c5cb67f04fb76162d3b&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fkpgg%2f2026-12-22%2fdoc-inkezqvt4905546.shtml&c=2583547850640478452&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  欧洲ETF-Vanguard MSCI（VGK）周二美股开盘上涨0.20%，报83.71美元。欧洲ETF-Vanguard MSCI当前市值约为289.73亿美元。 此前一个交易日，欧洲ETF-Vanguard MSCI收盘上涨1.14%，报81.96美元。过去5个交易日，欧洲ETF-Vanguard MSCI累计上涨1.25%。年初至今，欧洲ETF-Vanguard MSCI累计下跌1.23%。
- [欧洲ETF-Vanguard MSCI收涨0.57%，成交额1.93亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd9d8b574c5cb67f04fb76162d3b&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfaftp1238466.shtml&c=8103284948556761500&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，欧洲ETF-Vanguard MSCI（VGK）收涨0.57%，报84.02美元，成交额1.93亿美元，市值290.63亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 84.57 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 84.85 (-0.3%), 50d 86.32 (-2.0%), 200d 87.54 (-3.4%); 50d below 200d
Momentum: RSI(14) 47.6 | MACD -0.909 vs signal -0.846 (histogram -0.063)
Returns: 1d +1.2% | 5d +2.5% | 1m +2.4% | 3m -3.9%
52-week range: 79.18 - 93.19 (now 38.4% of the way up)
Volatility: ATR(14) 1.08 (1.3% of price) | annualised 20d 16.6%
Volume: 0.04x the 20-day average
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
Ratings by weight: buy 80.1% | hold 19.9% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +24.3% above the current prices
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
Share count change: 1 week: +0.2% (57.59M) over 7d | 1 month: -0.6% (-207.37M) over 32d | 3 months: -0.4% (-139.66M) over 90d
Shares outstanding: 436.55M | fund size: 36.92B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard FTSE Emerging Markets ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdd9f2c1a4fd7831fe6a0aaa7760f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvanguard-ftse-emerging-markets-index-fund-etf-shares-us9220428588&c=16767634429554103983&mkt=en-us)  
  <sub>Insider, 23h ago</sub>  
  Live Vanguard FTSE Emerging Markets ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.97 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 53.51 (-2.9%), 50d 55.12 (-5.7%), 200d 57.82 (-10.1%); 50d below 200d
Momentum: RSI(14) 40.9 | MACD -0.745 vs signal -0.744 (histogram -0.001)
Returns: 1d -1.8% | 5d +0.2% | 1m +2.7% | 3m -13.6%
52-week range: 50.62 - 61.44 (now 12.4% of the way up)
Volatility: ATR(14) 1.01 (1.9% of price) | annualised 20d 24.2%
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
Weighted price target: +66.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 1.42B | fund size: 73.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Milei Pledges US$120 Billion Peso Shield](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0ae4824fa581f0ba6deb28b124&url=https%3a%2f%2fwww.riotimesonline.com%2fmilei-pledges-us120-billion-peso-shield-2027%2f&c=7915024356204742780&mkt=en-us)  
  <sub>The Rio Times, 23h ago</sub>  
  Javier Milei says Argentina has US$120 billion to defend the peso in 2027, but most is credit lines and forecasts. See what really backs it.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 74.14 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 69.83 (+6.2%), 50d 75.04 (-1.2%), 200d 87.94 (-15.7%); 50d below 200d
Momentum: RSI(14) 60.0 | MACD -0.458 vs signal -1.499 (histogram 1.041)
Returns: 1d +1.2% | 5d +6.5% | 1m +14.8% | 3m -18.6%
52-week range: 64.56 - 102.94 (now 25.0% of the way up)
Volatility: ATR(14) 1.81 (2.4% of price) | annualised 20d 22.7%
Volume: 0.03x the 20-day average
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
Weighted price target: +53.6% above the current prices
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
Share count change: 1 week: -3.6% (-20.29M) over 7d | 1 month: -21.3% (-146.88M) over 32d | 3 months: -16.9% (-110.41M) over 90d
Shares outstanding: 7.33M | fund size: 543.23M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VOCÊ QUER TRABALHAR? EIS À OPORTUNIDADE: Sine Manaus oferta 300 vagas de emprego nesta quarta-feira (23/12)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddded14f4b73ba909fa048178dff&url=https%3a%2f%2fportaldozacarias.com.br%2fsite%2fnoticia%2fvoce-quer-trabalhar--eis-a-oportunidade--sine-manaus-oferta-300-vagas-de-emprego-nesta-quarta-feira--23-12-%2f&c=16153525209042020083&mkt=en-us)  
  <sub>Portal do Zacarias, 19h ago</sub>  
  A Prefeitura de Manaus, por meio do Sine Manaus, oferta 300 vagas de emprego em várias áreas de atuação, nesta quarta-feira, 23/12, das 8h às 14h. O candidato pode validar a Carteira Digital e ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 113.10 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 110.99 (+1.9%), 50d 113.28 (-0.2%), 200d 121.31 (-6.8%); 50d below 200d
Momentum: RSI(14) 52.8 | MACD 0.081 vs signal -0.379 (histogram 0.460)
Returns: 1d +0.8% | 5d +3.5% | 1m +11.4% | 3m -9.4%
52-week range: 101.51 - 137.69 (now 32.0% of the way up)
Volatility: ATR(14) 2.31 (2.0% of price) | annualised 20d 31.5%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 2.55M | fund size: 288.40M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Poland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde08408844ca977766c1763f0cee&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-poland-etf-us46429b6065&c=14039527490846282493&mkt=en-us)  
  <sub>Business Insider, 13h ago</sub>  
  Latest quote: 39.70 +0.03 (+0.08%) No data available Try again later Snapshot Updated Dec 23, 2026 04:35:49 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.90 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 40.39 (-1.2%), 50d 42.28 (-5.6%), 200d 41.12 (-3.0%); 50d above 200d
Momentum: RSI(14) 44.1 | MACD -0.899 vs signal -0.910 (histogram 0.012)
Returns: 1d +0.4% | 5d +3.9% | 1m +0.2% | 3m -10.5%
52-week range: 34.48 - 45.76 (now 48.0% of the way up)
Volatility: ATR(14) 0.76 (1.9% of price) | annualised 20d 28.6%
Volume: 0.06x the 20-day average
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
Weighted price target: +12.9% above the current prices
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
Share count change: 1 week: +1.6% (20.62M) over 7d | 1 month: +33.3% (324.47M) over 32d | 3 months: +75.1% (557.14M) over 90d
Shares outstanding: 32.55M | fund size: 1.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Evening wrap: ASX 200 rises as oil price surge lifts energy stocks – rare earths shares explode on US-China chip spat](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf0dc33459bb9c1d742f203c6dd&url=https%3a%2f%2fwww.msn.com%2fen-au%2fnews%2fother%2fevening-wrap-asx-200-rises-as-oil-price-surge-lifts-energy-stocks-rare-earths-shares-explode-on-us-china-chip-spat%2far-AA2kaXI2&c=15922941349218687615&mkt=en-us)  
  <sub>Market Index on MSN, 16h ago</sub>  
  The S&P/ASX 200 closed 77.9 points higher, up 0.88%.
- [澳大利亚ETF-iShares MSCI收涨0.68%，成交额6694.06万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf0dc33459bb9c1d742f203c6dd&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth0728401.shtml&c=17438727939646928430&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，澳大利亚ETF-iShares MSCI（EWA）收涨0.68%，报26.66美元，成交额6694.06万美元，市值11.84亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.86 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 27.46 (-2.2%), 50d 28.32 (-5.2%), 200d 28.80 (-6.7%); 50d below 200d
Momentum: RSI(14) 42.6 | MACD -0.581 vs signal -0.485 (histogram -0.096)
Returns: 1d +1.4% | 5d +3.5% | 1m +0.5% | 3m -5.3%
52-week range: 25.60 - 30.43 (now 26.1% of the way up)
Volatility: ATR(14) 0.44 (1.6% of price) | annualised 20d 23.5%
Volume: 0.02x the 20-day average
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
Weighted price target: -5.2% above the current prices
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
Share count change: 1 week: +2.9% (35.07M) over 7d | 1 month: +2.5% (30.46M) over 32d | 3 months: +2.5% (31.14M) over 90d
Shares outstanding: 47.05M | fund size: 1.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Canada ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddee114f435ebd0073d12cd4835d&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-canada-etf-us4642865095&c=5831857821723746335&mkt=en-us)  
  <sub>Business Insider, 26h ago</sub>  
  Latest quote: 57.12 +0.16 (+0.28%) No data available Try again later Snapshot Updated Dec 22, 2026 03:46:01 PM ET Historical Prices No data available Try again later ...
- [加拿大ETF-iShares MSCI收涨0.39%，成交额8210.19万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddee114f435ebd0073d12cd4835d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfaftp1246558.shtml&c=18416550740111814367&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，加拿大ETF-iShares MSCI（EWC）收涨0.39%，报57.18美元，成交额8210.19万美元，市值74.62亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.33 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 57.36 (-0.1%), 50d 58.89 (-2.6%), 200d 58.68 (-2.3%); 50d above 200d
Momentum: RSI(14) 48.0 | MACD -0.607 vs signal -0.637 (histogram 0.030)
Returns: 1d +0.6% | 5d +3.1% | 1m +4.4% | 3m -3.9%
52-week range: 53.21 - 62.64 (now 43.7% of the way up)
Volatility: ATR(14) 0.82 (1.4% of price) | annualised 20d 17.0%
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
Weighted price target: +9.9% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: +0.5% (41.58M) over 7d | 1 month: +0.6% (45.30M) over 32d | 3 months: +19.6% (1.27B) over 90d
Shares outstanding: 135.49M | fund size: 7.77B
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
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 50.58 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 50.38 (+0.4%), 50d 51.09 (-1.0%), 200d 51.18 (-1.2%); 50d below 200d
Momentum: RSI(14) 51.3 | MACD -0.518 vs signal -0.481 (histogram -0.037)
Returns: 1d +1.5% | 5d +4.9% | 1m +4.3% | 3m -1.5%
52-week range: 46.79 - 54.72 (now 47.7% of the way up)
Volatility: ATR(14) 0.78 (1.5% of price) | annualised 20d 20.1%
Volume: 0.07x the 20-day average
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
Weighted price target: +6.2% above the current prices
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
Share count change: 1 week: +1.9% (28.38M) over 7d | 1 month: +34.1% (380.19M) over 32d | 3 months: +102.1% (755.72M) over 90d
Shares outstanding: 29.58M | fund size: 1.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWD)

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [德国ETF-iShares MSCI收涨0.85%，成交额1941.93万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdde1853c4210b2217b0385065e97&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth0716213.shtml&c=10322366164228266456&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，德国ETF-iShares MSCI（EWG）收涨0.85%，报40.3美元，成交额1941.93万美元，市值19.34亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.70 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 40.03 (+1.7%), 50d 41.05 (-0.8%), 200d 41.79 (-2.6%); 50d below 200d
Momentum: RSI(14) 53.9 | MACD -0.415 vs signal -0.501 (histogram 0.086)
Returns: 1d +1.9% | 5d +4.8% | 1m +3.9% | 3m -2.8%
52-week range: 38.08 - 44.59 (now 40.2% of the way up)
Volatility: ATR(14) 0.58 (1.4% of price) | annualised 20d 18.0%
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
Weighted price target: +17.5% above the current prices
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
Shares outstanding: 79.50M | fund size: 3.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Italy ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdde83dc14fb5975ea72c67b4abea&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fewi&c=10563642463261866545&mkt=en-us)  
  <sub>Barron's, 22h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [意大利ETF-iShares MSCI收涨1.04%，成交额1420.52万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdde83dc14fb5975ea72c67b4abea&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth1659356.shtml&c=17856173663321625015&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，意大利ETF-iShares MSCI（EWI）收涨1.04%，报55.14美元，成交额1420.52万美元，市值11.62亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.57 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 54.91 (-0.6%), 50d 55.92 (-2.4%), 200d 58.15 (-6.2%); 50d below 200d
Momentum: RSI(14) 46.6 | MACD -0.763 vs signal -0.666 (histogram -0.097)
Returns: 1d +1.9% | 5d +0.6% | 1m -1.5% | 3m -10.2%
52-week range: 50.70 - 63.35 (now 30.6% of the way up)
Volatility: ATR(14) 0.90 (1.6% of price) | annualised 20d 23.4%
Volume: 0.26x the 20-day average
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
Ratings by weight: buy 90.8% | hold 9.2% | sell 0.0% (mean 2.04 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.2% above the current prices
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
Share count change: 1 week: +1.3% (13.55M) over 7d | 1 month: -10.1% (-118.44M) over 32d | 3 months: +4.7% (47.84M) over 90d
Shares outstanding: 19.39M | fund size: 1.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Japan's ¥151.7 Trillion Budget Is Affordable Only While Nominal Growth Outruns Its Interest Bill](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdddbb1c741bca61b3fa6daede66e&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fjapans-151-point-7-trillion-budget-is-affordable-only-while-nominal-growth-outruns-its-interest-bill-2612%2f&c=2826622819915072507&mkt=en-us)  
  <sub>ainvest, 12h ago</sub>  
  Japan's cabinet is due to approve a ¥151.7T FY2026 budget, 24% above ¥122.3T, though reclassification makes the underlying increase about 8%.
- [iShares MSCI Japan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdddbb1c741bca61b3fa6daede66e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-japan-etf-us46434g8226&c=13681968954991906737&mkt=en-us)  
  <sub>Insider, 15h ago</sub>  
  Live iShares MSCI Japan ETF price, chart, historical prices and fund holdings from Markets Insider.
- [BOJ minutes back gradual rate hikes, faster ETF sales starting January 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdddbb1c741bca61b3fa6daede66e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fboj-minutes-back-gradual-rate-hikes-faster-etf-sales-starting-january-2027%2far-AA2kbezN&c=9711083389389827049&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 17h ago</sub>  
  Bank of Japan board members agreed that the central bank should continue raising interest rates and gradually pare back monetary accommodation, according to the minutes of its October policy meeting ...
- [Asia markets diverge: Nikkei falls on BOJ rate-hike signals; Hang Seng jumps on Intel AI chip news](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdddbb1c741bca61b3fa6daede66e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fasia-markets-diverge-nikkei-falls-on-boj-rate-hike-signals-hang-seng-jumps-on-intel-ai-chip-news%2far-AA2kaL8U&c=5838126593581132549&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 16h ago</sub>  
  Asian equities were mixed on Wednesday as investors digested hawkish signals from the Bank of Japan alongside reports of major Chinese orders for Intel AI chips. Japan’s Nikkei 225 (NKY:IND) fell 1.31 ...
- [日本ETF-iShares MSCI收涨0.02%，成交额2.68亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdddbb1c741bca61b3fa6daede66e&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth0686354.shtml&c=10153213085419544599&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，日本ETF-iShares MSCI（EWJ）收涨0.02%，报89.46美元，成交额2.68亿美元，市值226.11亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.29 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 88.69 (+0.7%), 50d 90.83 (-1.7%), 200d 91.92 (-2.9%); 50d below 200d
Momentum: RSI(14) 50.8 | MACD -0.685 vs signal -0.959 (histogram 0.274)
Returns: 1d -0.2% | 5d +5.0% | 1m +7.0% | 3m -8.0%
52-week range: 80.46 - 99.32 (now 46.8% of the way up)
Volatility: ATR(14) 1.47 (1.6% of price) | annualised 20d 22.6%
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
Weighted price target: +18.7% above the current prices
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
Share count change: 1 week: -2.6% (-619.41M) over 7d | 1 month: -2.4% (-582.50M) over 32d | 3 months: +14.1% (2.89B) over 90d
Shares outstanding: 263.15M | fund size: 23.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Switzerland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdde41fc24483b486613107e8a6e8&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-switzerland-etf-us4642867497&c=8741580649413279556&mkt=en-us)  
  <sub>Business Insider, 21h ago</sub>  
  Copyright © 2026 Insider Inc. All rights reserved. Registration on or use of this site constitutes acceptance of our Terms of Service and Privacy Policy.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.67 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 62.56 (+0.2%), 50d 63.20 (-0.8%), 200d 61.92 (+1.2%); 50d above 200d
Momentum: RSI(14) 51.6 | MACD -0.566 vs signal -0.504 (histogram -0.062)
Returns: 1d +1.8% | 5d +3.6% | 1m +1.4% | 3m +3.8%
52-week range: 56.31 - 66.56 (now 62.0% of the way up)
Volatility: ATR(14) 0.76 (1.2% of price) | annualised 20d 16.9%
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
Weighted price target: +2.5% above the current prices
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
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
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
Weighted price target: +47.8% above the current prices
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
Shares outstanding: 5.55M | fund size: 340.05M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWN)

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Spain's GDP Beat Was Mostly More Hours Worked](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddea08d04c5487c6e9ded0dd31d4&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fspains-gdp-beat-was-mostly-more-hours-worked-2612%2f&c=9598711327262768082&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  Spain's Q3 GDP rose 0.7% QoQ and 2.7% YoY, driven mainly by more hours worked rather than productivity, INE data show.
- [西班牙ETF-iShares MSCI收涨1.13%，成交额1635.32万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddea08d04c5487c6e9ded0dd31d4&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafsx6897110.shtml&c=10698612825862705682&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，西班牙ETF-iShares MSCI（EWP）收涨1.13%，报55.42美元，成交额1635.32万美元，市值18.83亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.64 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 56.08 (-0.8%), 50d 57.22 (-2.8%), 200d 58.17 (-4.3%); 50d below 200d
Momentum: RSI(14) 46.4 | MACD -0.882 vs signal -0.800 (histogram -0.083)
Returns: 1d +1.5% | 5d +3.3% | 1m +0.4% | 3m -7.8%
52-week range: 51.63 - 63.23 (now 34.6% of the way up)
Volatility: ATR(14) 0.87 (1.6% of price) | annualised 20d 20.4%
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
Ratings by weight: buy 39.7% | hold 60.3% | sell 0.0% (mean 2.30 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.4% above the current prices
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
Shares outstanding: 37.35M | fund size: 2.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.84 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 83.88 (-12.0%), 50d 93.00 (-20.6%), 200d 96.27 (-23.3%); 50d below 200d
Momentum: RSI(14) 37.9 | MACD -4.730 vs signal -4.350 (histogram -0.380)
Returns: 1d -6.7% | 5d +4.1% | 1m -1.2% | 3m -34.4%
52-week range: 61.98 - 118.00 (now 21.2% of the way up)
Volatility: ATR(14) 4.50 (6.1% of price) | annualised 20d 76.3%
Volume: 0.08x the 20-day average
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
Weighted price target: +70.0% above the current prices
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
Share count change: 1 week: +0.5% (40.12M) over 7d | 1 month: -17.0% (-1.65B) over 32d | 3 months: +7.0% (526.79M) over 90d
Shares outstanding: 109.01M | fund size: 8.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming EWT)

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWU - iShares MSCI United Kingdom ETF Dividend History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bdde0e41f482a8cdf2720a6a9cd2a&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fEWU%2fdividends%2fhistory&c=11919237627117809888&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 45.98 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 46.36 (-0.8%), 50d 46.96 (-2.1%), 200d 46.96 (-2.1%); 50d below 200d
Momentum: RSI(14) 47.4 | MACD -0.496 vs signal -0.376 (histogram -0.120)
Returns: 1d +1.5% | 5d +2.8% | 1m +2.8% | 3m -2.4%
52-week range: 43.79 - 49.39 (now 39.1% of the way up)
Volatility: ATR(14) 0.64 (1.4% of price) | annualised 20d 19.5%
Volume: 0.02x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.98 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.8% above the current prices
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
Share count change: 1 week: +2.5% (91.40M) over 7d | 1 month: -2.1% (-78.69M) over 32d | 3 months: +1.3% (49.27M) over 90d
Shares outstanding: 80.58M | fund size: 3.70B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [墨西哥投资指数ETF-iShares MSCI收涨1.52%，成交额5630.05万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddfeeff34364a2ceb236f7482c94&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth1654331.shtml&c=17030052820534138187&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，墨西哥投资指数ETF-iShares MSCI（EWW）收涨1.52%，报70.65美元，成交额5630.05万美元，市值14.06亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 70.76 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 71.23 (-0.7%), 50d 73.63 (-3.9%), 200d 75.31 (-6.0%); 50d below 200d
Momentum: RSI(14) 46.5 | MACD -1.391 vs signal -1.337 (histogram -0.054)
Returns: 1d +1.7% | 5d +4.2% | 1m -2.0% | 3m -3.6%
52-week range: 67.05 - 81.23 (now 26.2% of the way up)
Volatility: ATR(14) 1.39 (2.0% of price) | annualised 20d 23.6%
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
Weighted price target: +14.9% above the current prices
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 125.32 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 137.86 (-9.1%), 50d 143.91 (-12.9%), 200d 164.54 (-23.8%); 50d below 200d
Momentum: RSI(14) 40.4 | MACD -5.452 vs signal -4.076 (histogram -1.375)
Returns: 1d -1.6% | 5d +5.0% | 1m +1.7% | 3m -32.5%
52-week range: 91.75 - 219.20 (now 26.3% of the way up)
Volatility: ATR(14) 6.51 (5.2% of price) | annualised 20d 76.1%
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
Share count change: 1 week: +9.4% (1.78B) over 7d | 1 month: -0.9% (-187.23M) over 32d | 3 months: +13.2% (2.41B) over 90d
Shares outstanding: 165.34M | fund size: 20.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming EWY)

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Brazil ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddfca2674b069c7c005dcfdfb9be&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-brazil-etf-us4642864007&c=13141490501046829478&mkt=en-us)  
  <sub>Business Insider, 25h ago</sub>  
  Latest quote: 29.90-0.04 (-0.13%) No data available Try again later Snapshot Updated Dec 23, 2026 09:04:01 AM ET Historical Prices No data available Try again later ...
- [巴西ETF-iShares MSCI收跌0.63%，成交额4.98亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddfca2674b069c7c005dcfdfb9be&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfaftp1246537.shtml&c=2571565626599114109&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，巴西ETF-iShares MSCI（EWZ）收跌0.63%，报29.94美元，成交额4.98亿美元，市值74.63亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [Mercado acompanha inflação no Brasil e nos EUA; Ibovespa em dólar sobe hoje (23)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddfca2674b069c7c005dcfdfb9be&url=https%3a%2f%2fwww.moneytimes.com.br%2fipca-15-e-dados-de-inflacao-nos-eua-mexem-com-mercado-o-que-esperar-do-ibovespa-hoje-igdl%2f&c=142929311724369717&mkt=en-us)  
  <sub>Money Times, 16h ago</sub>  
  Apesar da liquidez reduzida e da semana encurtada pelo feriado de Natal, a quarta-feira (23) reserva uma agenda importante para o mercado financeiro, ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.94 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 30.66 (-2.3%), 50d 33.24 (-9.9%), 200d 36.03 (-16.9%); 50d below 200d
Momentum: RSI(14) 42.7 | MACD -0.863 vs signal -0.974 (histogram 0.111)
Returns: 1d -0.6% | 5d +4.3% | 1m +4.9% | 3m -19.9%
52-week range: 28.54 - 43.54 (now 9.3% of the way up)
Volatility: ATR(14) 0.82 (2.7% of price) | annualised 20d 45.9%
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
Weighted price target: +33.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 200.55M | fund size: 6.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI South Africa ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0626204785acc3446da7d36f1f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-south-africa-etf-us4642867802&c=6489756991578953506&mkt=en-us)  
  <sub>Insider, 13h ago</sub>  
  Live iShares MSCI South Africa ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.32 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 60.26 (+0.1%), 50d 62.42 (-3.4%), 200d 66.04 (-8.7%); 50d below 200d
Momentum: RSI(14) 47.6 | MACD -0.778 vs signal -0.882 (histogram 0.104)
Returns: 1d +0.4% | 5d +2.6% | 1m +7.2% | 3m -9.2%
52-week range: 56.26 - 81.60 (now 16.0% of the way up)
Volatility: ATR(14) 1.32 (2.2% of price) | annualised 20d 28.0%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.97 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +28.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 7.90M | fund size: 476.53M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold slips below $3,600 as rising oil prices reinforce Fed rate hike bets](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd90e0f40518e37567e2a2c75d4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fgold-slips-below-3-600-as-rising-oil-prices-reinforce-fed-rate-hike-bets%2far-AA2ka1ai&c=13019109681978559235&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 24h ago</sub>  
  Gold futures fell for a third straight session Tuesday as rising oil prices helped boost U.S. Treasury yields and reinforced bets of Federal Reserve rate hikes next year. Benchmark crude oil prices ...
- [Tech Stock Short Sellers Are Nearing Full Position Covers; Where Is Gold and the Federal Reserve Heading?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd90e0f40518e37567e2a2c75d4&url=https%3a%2f%2fwww.techflowpost.com%2fen-US%2farticle%2f36361%2ftony-greer-were-set-up-to-eviscerate&c=9147528147757019307&mkt=en-us)  
  <sub>techflowpost, 13h ago</sub>  
  Lacking bearish catalysts at year-end, Tony Greer analyzes the tech stock short squeeze, gold support, and the Federal Reserve's boundaries.
- [VanEck Gold Miners ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd90e0f40518e37567e2a2c75d4&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvaneck-gold-miners-etf-us92189f1066&c=3954378611205053520&mkt=en-us)  
  <sub>Insider, 14h ago</sub>  
  Live VanEck Gold Miners ETF price, chart, historical prices and fund holdings from Markets Insider.
- [VanEck Gold Miners ETF (GDX)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd90e0f40518e37567e2a2c75d4&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fGDX%2fseasonality%2f&c=13186595136831654863&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [Goehring & Rozencwajg Q3 2026 Natural Resource Market Commentary](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd90e0f40518e37567e2a2c75d4&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979826-goehring-and-rozencwajg-q3-2026-natural-resource-market-commentary&c=2236888924972119843&mkt=en-us)  
  <sub>Seeking Alpha, 22h ago</sub>  
  Goehring & Rozencwajg analyze 2026 commodity divergences across oil, uranium, platinum, coal, gold, and copper. Read their contrarian 2027 outlook now.
- [金矿指数ETF-Market Vectors 美交所收跌0.55%，成交额9.21亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd90e0f40518e37567e2a2c75d4&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth0685936.shtml&c=7994469603217836032&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，金矿指数ETF-Market Vectors 美交所（GDX）收跌0.55%，报76.05美元，成交额9.21亿美元，市值242.49亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [【アーカイブ放映の受付開始】自治体の「頼みたい」と企業の「提案したい」は、なぜすれ違うのか 好評の「官民連携ラボ #2」を ...](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd90e0f40518e37567e2a2c75d4&url=https%3a%2f%2fwww.the-miyanichi.co.jp%2fpressrelease%2fprtimes%2f1367171.html&c=15359605098842456344&mkt=en-us)  
  <sub>宮崎日日新聞社, 11h ago</sub>  
  ～葉山町の全24部署調査と対談、都城市「AI相談窓口」の導入事例、自治体DXに必要な「閉じる力」。アンケートでは約9割が「満足」「やや満足」と回答～ 一般社団法人自治体DX推進協議会（所在地：東京都港区、以下「GDX」）は、2026年12月16日（水）にオンラインで開催した無料セミナー「官民連携ラボ #2」（テーマ：自治体の「頼みたい」と企業の「提案したい」は、なぜすれ違うのか）について、アーカイ ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.42 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 78.24 (-2.3%), 50d 80.52 (-5.1%), 200d 86.15 (-11.3%); 50d below 200d
Momentum: RSI(14) 44.7 | MACD -1.079 vs signal -0.971 (histogram -0.108)
Returns: 1d -0.1% | 5d -0.1% | 1m +11.7% | 3m -18.3%
52-week range: 68.40 - 115.84 (now 16.9% of the way up)
Volatility: ATR(14) 2.87 (3.8% of price) | annualised 20d 46.1%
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
Weighted price target: +22.1% above the current prices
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
Share count change: 1 week: -1.7% (-421.74M) over 7d | 1 month: -4.1% (-1.03B) over 32d | 3 months: -1.7% (-420.18M) over 90d
Shares outstanding: 317.64M | fund size: 24.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Cybersecurity, cloud software shine in a mixed 2026 for SaaS](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc594b7444db47182fe0059f6f9&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fcybersecurity-cloud-software-shine-in-a-mixed-2026-for-saas%2far-AA2k9Nxk&c=8127675603846765308&mkt=en-us)  
  <sub>Stocktwits on MSN, 17h ago</sub>  
  Cybersecurity emerged as a clear winner, with Palo Alto Networks and Okta gaining over 160% in the year. ・Major deals, including the $44-billion CrowdStrike-Zscaler merger and Schneider Electric’s ...
- [iShares Expanded Tech-Software Sector ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc594b7444db47182fe0059f6f9&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-expanded-tech-software-sector-etf-us4642875151&c=7297180070538033476&mkt=en-us)  
  <sub>Insider, 25h ago</sub>  
  Live iShares Expanded Tech-Software Sector ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.43 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 99.58 (+3.9%), 50d 102.00 (+1.4%), 200d 96.15 (+7.6%); 50d above 200d
Momentum: RSI(14) 56.7 | MACD 0.426 vs signal -0.425 (histogram 0.852)
Returns: 1d -1.1% | 5d +7.1% | 1m +12.8% | 3m -4.3%
52-week range: 74.67 - 112.67 (now 75.7% of the way up)
Volatility: ATR(14) 2.99 (2.9% of price) | annualised 20d 31.0%
Volume: 0.01x the 20-day average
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
Weighted price target: +18.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 12.50M | fund size: 1.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [HDFC AMC launches BSE Capital Markets ETF; NFO opens on December 24](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf47964420fb700f3fffc6d3e17&url=https%3a%2f%2fwww.fortuneindia.com%2fmarkets%2fhdfc-amc-launches-bse-capital-markets-etf-nfo-opens-on-december-24%2f177677&c=2149483980286217389&mkt=en-us)  
  <sub>Fortune India, 9h ago</sub>  
  The open-ended scheme will track the BSE Capital Markets Index and offer investors exposure to 23 companies across India's capital markets ecosystem. HDFC Asset Management Company (HDFC AMC), the ...
- [How Is Betashares India Quality ETF Positioned Across Domestic Industries? (ASX:IIND)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf47964420fb700f3fffc6d3e17&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2fhow-is-betashares-india-quality-etf-positioned-across-domestic-industries-asxiind&c=17343883996182813620&mkt=en-us)  
  <sub>kalkine, 20h ago</sub>  
  The latest listed announcement, dated 4 December 2026, concerns November units on issue disclosure and forms part of the fund’s ongoing disclosure obligations.
- [IPO mutual funds vs direct IPO investing: Which strategy works better for retail investors?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf47964420fb700f3fffc6d3e17&url=https%3a%2f%2fwww.businesstoday.in%2fmutual-funds%2fstory%2fipo-mutual-funds-vs-direct-ipo-investing-which-strategy-works-better-for-retail-investors-575290-2026-12-23&c=6770007506561498043&mkt=en-us)  
  <sub>Business Today, 14h ago</sub>  
  With India's IPO fundraising hitting a record ₹1.84 lakh crore in 2026, IPO-focused mutual funds and ETFs offer retail investors an alternative to direct IPO applications. Here's how the two ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.18 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 52.91 (-1.4%), 50d 50.75 (+2.8%), 200d 49.15 (+6.2%); 50d above 200d
Momentum: RSI(14) 49.1 | MACD 0.460 vs signal 0.686 (histogram -0.227)
Returns: 1d -0.9% | 5d -2.0% | 1m -1.4% | 3m +8.6%
52-week range: 45.42 - 54.56 (now 74.0% of the way up)
Volatility: ATR(14) 0.52 (1.0% of price) | annualised 20d 12.8%
Volume: 0.05x the 20-day average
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
Weighted price target: +16.5% above the current prices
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
Share count change: 1 week: +0.5% (36.31M) over 7d | 1 month: +27.6% (1.62B) over 32d | 3 months: +3.3% (236.35M) over 90d
Shares outstanding: 143.64M | fund size: 7.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Aerospace & Defense ETF (ITA)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc9d0804d0099ef57da7939b6d5&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fITA%2fseasonality%2f&c=4927901233891336915&mkt=en-us)  
  <sub>Yahoo Finance, 16h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 74.94 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 72.14 (+3.9%), 50d 70.64 (+6.1%), 200d 74.86 (+0.1%); 50d below 200d
Momentum: RSI(14) 60.7 | MACD 0.827 vs signal 0.622 (histogram 0.205)
Returns: 1d +0.4% | 5d +5.2% | 1m +13.3% | 3m +5.1%
52-week range: 66.17 - 84.41 (now 48.1% of the way up)
Volatility: ATR(14) 1.55 (2.1% of price) | annualised 20d 24.1%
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
Weighted price target: +12.3% above the current prices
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
Share count change: 1 week: +1.8% (215.50M) over 7d | 1 month: -8.6% (-1.16B) over 32d | 3 months: +159.6% (7.54B) over 90d
Shares outstanding: 163.65M | fund size: 12.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Transportation ETF (IYT)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddcbdeed4cee9f1c73adec5f8b03&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fIYT%2fchart%2f&c=4759215429796569054&mkt=en-us)  
  <sub>Yahoo Finance, 16h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [运输指数ETF-iShares收涨0.32%，成交额2409.01万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddcbdeed4cee9f1c73adec5f8b03&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth1646630.shtml&c=5355206031870025567&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，运输指数ETF-iShares（IYT）收涨0.32%，报79.06美元，成交额2409.01万美元，市值19.57亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 79.56 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 80.61 (-1.3%), 50d 81.25 (-2.1%), 200d 82.05 (-3.0%); 50d below 200d
Momentum: RSI(14) 47.1 | MACD -1.025 vs signal -0.828 (histogram -0.197)
Returns: 1d +1.0% | 5d +3.7% | 1m +1.2% | 3m -0.3%
52-week range: 72.18 - 90.01 (now 41.4% of the way up)
Volatility: ATR(14) 1.56 (2.0% of price) | annualised 20d 22.7%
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
Weighted price target: +24.2% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: +1.4% (27.67M) over 7d | 1 month: +4.1% (80.13M) over 32d | 3 months: -6.6% (-144.72M) over 90d
Shares outstanding: 25.79M | fund size: 2.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [区域银行指数ETF-SPDR KBW收跌0.15%，成交额8.39亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddbacd24478f94853ae01007468d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth1632689.shtml&c=2790057991042953145&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，区域银行指数ETF-SPDR KBW（KRE）收跌0.15%，报60.61美元，成交额8.39亿美元，市值45.94亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.81 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 64.98 (-6.4%), 50d 68.90 (-11.7%), 200d 70.73 (-14.0%); 50d below 200d
Momentum: RSI(14) 23.6 | MACD -2.633 vs signal -2.335 (histogram -0.298)
Returns: 1d +0.2% | 5d +0.9% | 1m -11.0% | 3m -13.6%
52-week range: 60.24 - 77.93 (now 3.2% of the way up)
Volatility: ATR(14) 1.28 (2.1% of price) | annualised 20d 16.3%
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
Weighted price target: +34.9% above the current prices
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
Share count change: 1 week: +0.4% (14.94M) over 7d | 1 month: +13.4% (469.65M) over 32d | 3 months: +17.6% (594.81M) over 90d
Shares outstanding: 65.51M | fund size: 3.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street seeks to expand its Saudi Arabia business](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde01c1a545109a972ddbbf3ffc2d&url=https%3a%2f%2fwww.argaam.com%2fen%2farticle%2farticledetail%2fid%2f1963206&c=1777690245759574030&mkt=en-us)  
  <sub>Argaam, 10h ago</sub>  
  State Street, the world's fourth-largest asset manager, aims to strengthen its presence in Saudi Arabia by expanding its focus on family offices, weal ...
- [Brent Declines After Trump Says ‘No Immediate Plan’ To Attack Iran, Saudi Crude Exports Hit Eight-Month High, Oil Stocks Rally In 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde01c1a545109a972ddbbf3ffc2d&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fbrent-declines-after-trump-says-no-immediate-plan-to-attack-iran-saudi-crude-exports-hit-eight-month-high-oil-stocks-rally-in-2026%2fcNdKQBPRaID&c=3627914802759985983&mkt=en-us)  
  <sub>Stocktwits, 17h ago</sub>  
  Brent crude, the global oil benchmark, fell nearly 1% to $92.98 a barrel late Tuesday, while WTI crude also fell 0.72% to $83.73 a barrel.
- [Sadif Upgrades Arab National Bank to Strong Buy, Lowers PT](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde01c1a545109a972ddbbf3ffc2d&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fsadif-upgrades-arab-national-bank-to-strong-buy-lowers-pt-ce7959dadf8cf426&c=16197890849038386860&mkt=en-us)  
  <sub>MarketScreener, 9h ago</sub>  
  Arab National Bank is a Saudi Arabia-based banking company. The Company provides a full range of banking services, including Shariah-compliant non-commission-based products. Its o ...
- [Naqi Water Co. Receives Desalination Plant for Riyadh Factory in Saudi Arabia](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde01c1a545109a972ddbbf3ffc2d&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fnaqi-water-co-receives-desalination-plant-for-riyadh-factory-in-saudi-arabia-ce7959dadf8bfe22&c=10662414707961177620&mkt=en-us)  
  <sub>MarketScreener, 10h ago</sub>  
  Naqi Water Company SJSC is a Saudi Arabia-based company engaged in the production and bottling of purified water. The Company is primarily involved in the production and bottling ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.79 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 34.85 (-3.0%), 50d 34.95 (-3.3%), 200d 37.32 (-9.4%); 50d below 200d
Momentum: RSI(14) 34.4 | MACD -0.404 vs signal -0.262 (histogram -0.143)
Returns: 1d -0.5% | 5d +0.7% | 1m -3.3% | 3m -9.1%
52-week range: 33.48 - 40.63 (now 4.4% of the way up)
Volatility: ATR(14) 0.35 (1.0% of price) | annualised 20d 15.5%
Volume: 0.02x the 20-day average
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
Weighted price target: +19.2% above the current prices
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
Share count change: 1 week: +2.8% (14.93M) over 7d | 1 month: +4.8% (25.35M) over 32d | 3 months: -4.1% (-23.58M) over 90d
Shares outstanding: 16.47M | fund size: 556.54M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI China ETF (MCHI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf34eeb44edb1df55d2df512757&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fMCHI%2fseasonality%2f&c=8850008774580383959&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [MCHI Rejected at $47.59 Resistance, $45.03 Support Next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf34eeb44edb1df55d2df512757&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f34%2fPrice-Driven_Insight_from_MCHI_for_Rule-Based_Strategy_122226095402_1797994442.html&c=7109198004962688819&mkt=en-us)  
  <sub>Stock Traders Daily, 20h ago</sub>  
  MCHI was rejected at long-term resistance of $47.59 on Nov 18 and is moving toward support at $45.03. Mixed signals across timeframes. Dec 22 analysis.
- [China weighs rare earth export ban in retaliation for U.S. chip bill - report](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf34eeb44edb1df55d2df512757&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686022-china-weighs-rare-earth-export-ban-in-retaliation-for-us-chip-bill---report&c=7007201900222613354&mkt=en-us)  
  <sub>Seeking Alpha, 12h ago</sub>  
  China is considering broader restrictions on rare earth exports, including a possible outright ban, in response to U.S. legislation targeting its access to advanced artificial intelligence chips and ...
- [Asia markets diverge: Nikkei falls on BOJ rate-hike signals; Hang Seng jumps on Intel AI chip news](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf34eeb44edb1df55d2df512757&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685988-asia-markets-diverge-nikkei-falls-on-boj-rate-hike-signals-hang-seng-jumps-on-intel-ai-chip-news&c=13370484636532929038&mkt=en-us)  
  <sub>Seeking Alpha, 16h ago</sub>  
  Asian equities were mixed on Wednesday as investors digested hawkish signals from the Bank of Japan alongside reports of major Chinese orders for Intel AI chips.
- [中国ETF-iShares MSCI收涨0.3%，成交额1.03亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf34eeb44edb1df55d2df512757&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfaftp1249873.shtml&c=5117771844675366930&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，中国ETF-iShares MSCI（MCHI）收涨0.3%，报46.9美元，成交额1.03亿美元，市值53.56亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [中国ETF-iShares MSCI开盘下跌0.51%，报46.52美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddf34eeb44edb1df55d2df512757&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-22%2fdetail-inkezqvq0851163.d.html%3fvt%3d4&c=10032338674899060295&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  中国ETF-iShares MSCI（MCHI）周二美股开盘下跌0.51%，报46.52美元。中国ETF-iShares MSCI当前市值约为53.25亿美元。此前一个交易日，中国ETF-iShares MSCI收盘上涨0.75%，报46.76美元。过去5个交 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.03 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 46.92 (+0.2%), 50d 48.65 (-3.3%), 200d 53.43 (-12.0%); 50d below 200d
Momentum: RSI(14) 46.5 | MACD -0.621 vs signal -0.744 (histogram 0.123)
Returns: 1d +0.6% | 5d +2.5% | 1m +2.2% | 3m -11.5%
52-week range: 45.88 - 64.26 (now 6.3% of the way up)
Volatility: ATR(14) 0.64 (1.4% of price) | annualised 20d 19.1%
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
Weighted price target: +61.3% above the current prices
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
Share count change: 1 week: +1.0% (53.52M) over 7d | 1 month: -0.2% (-12.45M) over 32d | 3 months: -0.2% (-12.06M) over 90d
Shares outstanding: 116.54M | fund size: 5.48B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Trading the close market recap - 12/22/2026: Holiday market chop, semiconductor selloff & key technical levels](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc457864414a4456e0c13b3d666&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2ftrading-the-close-market-recap-12-22-2026-holiday-market-chop-semiconductor-selloff-key-technical-levels%2far-AA2k9zcg&c=3289495921369234153&mkt=en-us)  
  <sub>Verified Investing on MSN, 25h ago</sub>  
  Analyze holiday-week market trends, semiconductor selloffs, key S&P 500 and QQQ levels, Treasury yields, the dollar, precious metals, Bitcoin, and critical trade setups ahead of PCE data.
- [Dow Jones Futures Rise After Market Falls From Key Levels, Nvidia, Anthropic Tumble; Fed Inflation Data Due](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc457864414a4456e0c13b3d666&url=https%3a%2f%2fwww.investors.com%2fmarket-trend%2fstock-market-today%2fdow-jones-futures-market-falls-nvidia-anthropic-ai-stocks-tumble-fed-inflation-data%2f&c=11796706257823334473&mkt=en-us)  
  <sub>Investor's Business Daily, 25h ago</sub>  
  The stock market retreated Tuesday, with the Nasdaq falling from a key level. Chip and AI hardware plays dived after Congress passed new AI chip export curbs, while Nvidia ( NVDA) got a credit rating ...
- [Nasdaq Slips as Chip Stocks Pull Back After Export-control Bills](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc457864414a4456e0c13b3d666&url=https%3a%2f%2fwww.briefs.co%2fnews%2fnasdaq-slips-as-chip-stocks-pull-back-after-export-control-b%2f&c=9855277611450226612&mkt=en-us)  
  <sub>briefs, 32h ago</sub>  
  Nasdaq drops 1.2% as major chipmakers slide after US export-control bills raise regulatory risks for AI and semiconductor markets.
- [Añadir a una lista](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc457864414a4456e0c13b3d666&url=https%3a%2f%2fes.marketscreener.com%2fcotizacion%2fetf%2fVANECK-SEMICONDUCTOR-ETF--29426371%2fcomponentes%2f&c=11937083888924797918&mkt=en-us)  
  <sub>es.marketscreener, 26h ago</sub>  
  NVIDIA Corporation 22,07 % Broadcom Inc. 8,29 % Micron Technology, Inc. 7,78 % Desconocido 7,01 % Applied Materials, Inc. 6,74 % Líneas 6 a 10 28,30 % Resto de la cartera 19,82 % ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 442.48 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 439.88 (+0.6%), 50d 482.02 (-8.2%), 200d 528.81 (-16.3%); 50d below 200d
Momentum: RSI(14) 47.3 | MACD -8.199 vs signal -14.819 (histogram 6.620)
Returns: 1d -5.0% | 5d +8.0% | 1m +10.6% | 3m -26.4%
52-week range: 359.70 - 668.91 (now 26.8% of the way up)
Volatility: ATR(14) 23.71 (5.4% of price) | annualised 20d 67.3%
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
Weighted price target: +53.0% above the current prices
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
Share count change: 1 week: -11.4% (-7.31B) over 7d | 1 month: -13.5% (-8.86B) over 32d | 3 months: +13.0% (6.53B) over 90d
Shares outstanding: 128.47M | fund size: 56.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Turkey's $20 Billion Fund Run, the 4,000% Return, and the Ban Aimed at the Wrong Problem](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0361e44b04a8c0865419c1ff76&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fturkeys-20-billion-fund-run-the-4-000-percent-return-and-the-ban-aimed-at-the-wrong-problem-2612%2f&c=10024401914419919306&mkt=en-us)  
  <sub>ainvest, 10h ago</sub>  
  A draft bill would bar some officials and close relatives from stock trading, but the article argues it misses illiquid fund marks; MSCI MSCI+0.39% warned of possible reclassification by June 2027.
- [Turkey Considers Rewarding Whistleblowers to Stave Off New Fund Scandals](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0361e44b04a8c0865419c1ff76&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fturkey-considers-rewarding-whistleblowers-to-stave-off-new-fund-scandals-2612%2f&c=14927442897481686027&mkt=en-us)  
  <sub>ainvest, 11h ago</sub>  
  Turkey is considering paying financial-crime whistleblowers, led by Erdogan's AK Party and Treasury, after a fund scandal.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.45 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 28.72 (-4.4%), 50d 30.36 (-9.6%), 200d 37.10 (-26.0%); 50d below 200d
Momentum: RSI(14) 34.8 | MACD -0.895 vs signal -0.874 (histogram -0.021)
Returns: 1d -1.9% | 5d -0.0% | 1m -7.2% | 3m -26.8%
52-week range: 27.06 - 43.74 (now 2.3% of the way up)
Volatility: ATR(14) 0.55 (2.0% of price) | annualised 20d 28.7%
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
Weighted price target: +35.7% above the current prices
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
Shares outstanding: 15.65M | fund size: 429.59M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Be a Brokerage Landlord: 3 REIT ETFs to Buy](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd5082d4294bb71d650006edfb7&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fRSPR-A%2fpressreleases%2f2288887%2fbe-a-brokerage-landlord-3-reit-etfs-to-buy%2f&c=17241041054511637563&mkt=en-us)  
  <sub>The Globe and Mail, 31h ago</sub>  
  Detailed price information for Invesco S&P 500 E.W. Real Estate ETF (RSPR-A) from The Globe and Mail including charting and trades.
- [Vanguard Real Estate Index Fund ETF Shares (VNQ)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd5082d4294bb71d650006edfb7&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fVNQ%2fseasonality%2f&c=3902560766301086658&mkt=en-us)  
  <sub>Yahoo Finance, 16h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [不动产信托指数ETF-Vanguard收涨0.65%，成交额2.73亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd5082d4294bb71d650006edfb7&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafsx6870578.shtml&c=6074406990561801235&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，不动产信托指数ETF-Vanguard（VNQ）收涨0.65%，报96.06美元，成交额2.73亿美元，市值388.29亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 96.39 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 95.52 (+0.9%), 50d 94.61 (+1.9%), 200d 95.09 (+1.4%); 50d below 200d
Momentum: RSI(14) 56.8 | MACD 0.254 vs signal 0.238 (histogram 0.015)
Returns: 1d +1.0% | 5d +1.9% | 1m +4.1% | 3m +5.4%
52-week range: 87.00 - 100.95 (now 67.3% of the way up)
Volatility: ATR(14) 1.33 (1.4% of price) | annualised 20d 12.5%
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
Weighted price target: +10.4% above the current prices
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
Share count change: 1 week: -1.1% (-775.56M) over 7d | 1 month: -1.3% (-900.04M) over 32d | 3 months: -2.8% (-2.03B) over 90d
Shares outstanding: 733.77M | fund size: 70.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Biotech ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddbea2714f12b552e6a3164dd320&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fspdr-sp-biotech-etf-us78464a8707&c=11712111735741111465&mkt=en-us)  
  <sub>Insider, 13h ago</sub>  
  Live State Street SPDR S&P Biotech ETF price, chart, historical prices and fund holdings from Markets Insider.
- [State Street SPDR S&P Biotech ETF (XBI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddbea2714f12b552e6a3164dd320&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXBI%2fseasonality%2f&c=13154069266911196819&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 156.14 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 158.95 (-1.8%), 50d 154.06 (+1.4%), 200d 146.87 (+6.3%); 50d above 200d
Momentum: RSI(14) 49.1 | MACD 0.918 vs signal 1.296 (histogram -0.378)
Returns: 1d -1.3% | 5d +0.7% | 1m +11.4% | 3m +0.6%
52-week range: 118.78 - 169.55 (now 73.6% of the way up)
Volatility: ATR(14) 3.96 (2.5% of price) | annualised 20d 32.6%
Volume: 0.05x the 20-day average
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
Weighted price target: -2.8% above the current prices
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
Share count change: 1 week: -2.9% (-315.73M) over 7d | 1 month: -10.7% (-1.26B) over 32d | 3 months: -6.1% (-684.77M) over 90d
Shares outstanding: 67.70M | fund size: 10.57B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [房屋建筑商指数ETF-SPDR收跌0.12%，成交额1.33亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd7d18a4e73ad0bdc7ce9553f69&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafsx6900865.shtml&c=7693259078089110219&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，房屋建筑商指数ETF-SPDR（XHB）收跌0.12%，报94.82美元，成交额1.33亿美元，市值15.69亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.08 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 100.07 (-5.0%), 50d 99.83 (-4.8%), 200d 102.75 (-7.5%); 50d below 200d
Momentum: RSI(14) 38.3 | MACD -1.518 vs signal -0.765 (histogram -0.754)
Returns: 1d +0.2% | 5d -0.8% | 1m -1.6% | 3m -2.1%
52-week range: 92.84 - 121.36 (now 7.9% of the way up)
Volatility: ATR(14) 2.30 (2.4% of price) | annualised 20d 25.5%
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
Weighted price target: +9.5% above the current prices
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
Share count change: 1 week: +2.3% (34.53M) over 7d | 1 month: -3.4% (-53.82M) over 32d | 3 months: +17.2% (225.18M) over 90d
Shares outstanding: 16.10M | fund size: 1.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLB - State Street Materials Select Sector SPDR ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd3c9cf41218a94a37239416dab&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fXLB%2fdividends%2fdividend-growth&c=2386194145729632190&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 49.27 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 50.41 (-2.3%), 50d 51.08 (-3.5%), 200d 51.02 (-3.4%); 50d above 200d
Momentum: RSI(14) 43.8 | MACD -0.713 vs signal -0.542 (histogram -0.171)
Returns: 1d +0.9% | 5d +2.6% | 1m +1.9% | 3m -2.0%
52-week range: 45.35 - 53.90 (now 45.8% of the way up)
Volatility: ATR(14) 0.94 (1.9% of price) | annualised 20d 23.6%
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
Weighted price target: +13.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 71.92M | fund size: 3.54B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Goldman sees Disney as ‘multi-year earnings compounder,’ raises DIS target on parks and ‘Avengers’ strength](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc2b6794dc7ab67c93fb64eeb25&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fgoldman-sees-disney-as-multi-year-earnings-compounder-raises-dis-target-on-parks-and-avengers-strength%2far-AA2kbID8&c=7910871280580786748&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 10h ago</sub>  
  Goldman expects Disney’s fiscal first-quarter earnings to beat Wall Street estimates, with domestic parks momentum and a record-breaking Marvel opening supporting results.
- [State Street Communication Services Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc2b6794dc7ab67c93fb64eeb25&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-communication-services-select-sector-spdr-etf-us81369y8527&c=14034705741925362224&mkt=en-us)  
  <sub>Business Insider, 13h ago</sub>  
  State Street Communication Services Select Sector SPDR ETF price chart Latest quote: 116.50 +0.27 (+0.23%) No data available Try again later Snapshot Updated Dec 23, 2026 07:36:01 AM ET Historical ...
- [SPDR通信服务ETF收涨0.87%，成交额5.78亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc2b6794dc7ab67c93fb64eeb25&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-23%2fdoc-inkfafth0686069.shtml&c=4882678473417454598&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月23日，SPDR通信服务ETF（XLC）收涨0.87%，报116.23美元，成交额5.78亿美元，市值237.11亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 116.70 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 110.05 (+6.0%), 50d 107.61 (+8.4%), 200d 111.30 (+4.9%); 50d below 200d
Momentum: RSI(14) 67.3 | MACD 1.876 vs signal 1.183 (histogram 0.693)
Returns: 1d +1.3% | 5d +8.0% | 1m +16.7% | 3m +3.7%
52-week range: 99.90 - 120.08 (now 83.3% of the way up)
Volatility: ATR(14) 2.37 (2.0% of price) | annualised 20d 21.8%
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
Weighted price target: +19.2% above the current prices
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
Share count change: 1 week: -2.0% (-489.15M) over 7d | 1 month: -3.0% (-724.84M) over 32d | 3 months: +3.6% (820.58M) over 90d
Shares outstanding: 202.54M | fund size: 23.64B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [10 foreign energy stocks with Strong Buy Quant Ratings heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddb5aff345179637f0f1ffe797c8&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686037-10-foreign-energy-stocks-with-strong-buy-quant-ratings-heading-into-2027&c=5955618726517654777&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  Ten foreign energy stocks earn Seeking Alpha Strong Buy Quant Ratings of 4.83 to 4.98 heading into 2027, led by Okeanis Eco Tankers at 4.98.
- [Brent Declines After Trump Says ‘No Immediate Plan’ To Attack Iran, Saudi Crude Exports Hit Eight-Month High, Oil Stocks Rally In 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddb5aff345179637f0f1ffe797c8&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fbrent-declines-after-trump-says-no-immediate-plan-to-attack-iran-saudi-crude-exports-hit-eight-month-high-oil-stocks-rally-in-2026%2fcNdKQBPRaID&c=3627914802759985983&mkt=en-us)  
  <sub>Stocktwits, 17h ago</sub>  
  Brent crude, the global oil benchmark, fell nearly 1% to $92.98 a barrel late Tuesday, while WTI crude also fell 0.72% to $83.73 a barrel.
- [Oil prices pop 3%-plus as attacks on shipping, infrastructure spread across Persian Gulf](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddb5aff345179637f0f1ffe797c8&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2foil-prices-pop-3-plus-as-attacks-on-shipping-infrastructure-spread-across-persian-gulf%2far-AA2kabWa&c=17910044740762276908&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 22h ago</sub>  
  Crude oil futures jumped more than 3% on Tuesday as increased attacks against commercial shipping and energy infrastructure in the Middle East raise concerns about oil flows out of the region. At ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.53 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 60.98 (+0.9%), 50d 63.64 (-3.3%), 200d 60.34 (+2.0%); 50d above 200d
Momentum: RSI(14) 51.1 | MACD -0.963 vs signal -1.083 (histogram 0.120)
Returns: 1d +1.6% | 5d +8.0% | 1m +1.7% | 3m -1.3%
52-week range: 44.20 - 70.02 (now 67.1% of the way up)
Volatility: ATR(14) 1.32 (2.1% of price) | annualised 20d 27.2%
Volume: 0.10x the 20-day average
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
Weighted price target: +15.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 186.42M | fund size: 11.47B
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
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.47 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 55.54 (-0.1%), 50d 56.19 (-1.3%), 200d 54.39 (+2.0%); 50d above 200d
Momentum: RSI(14) 49.9 | MACD -0.553 vs signal -0.546 (histogram -0.007)
Returns: 1d +1.0% | 5d +5.0% | 1m +1.7% | 3m +1.7%
52-week range: 47.81 - 59.20 (now 67.3% of the way up)
Volatility: ATR(14) 0.89 (1.6% of price) | annualised 20d 17.6%
Volume: 0.05x the 20-day average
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
Weighted price target: +8.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 883.44M | fund size: 49.01B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 9 headline(s), none naming XLF)

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should You Invest in the Vanguard Industrials Index Fund ETF Shares (VIS)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc7a35e4a66b57a681d72f6b348&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fshould-you-invest-in-the-vanguard-industrials-index-fund-etf-shares-vis-2612%2f&c=11229461439958951124&mkt=en-us)  
  <sub>ainvest, 10h ago</sub>  
  Designed to provide broad exposure to the Industrials - Broad segment of the equity market, the Vanguard Industrials Index Fund ETF Shares (VIS) is a passively managed exchange traded fund launched on ...
- [Masco Corporation stock: Is MAS outperforming the industrial sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc7a35e4a66b57a681d72f6b348&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fmasco-corporation-stock-is-mas-outperforming-the-industrial-sector%2far-AA2k99NK&c=11184908399383251893&mkt=en-us)  
  <sub>Barchart on MSN, 29h ago</sub>  
  Headquartered in Livonia, Michigan, Masco Corporation (MAS) is a leading manufacturer of branded home improvement and building products, with a history dating back to its incorporation in 1929. Over ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 167.29 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 165.71 (+1.0%), 50d 166.35 (+0.6%), 200d 172.35 (-2.9%); 50d below 200d
Momentum: RSI(14) 53.3 | MACD -0.478 vs signal -0.713 (histogram 0.234)
Returns: 1d +0.3% | 5d +5.1% | 1m +7.0% | 3m -1.7%
52-week range: 155.12 - 186.51 (now 38.8% of the way up)
Volatility: ATR(14) 3.01 (1.8% of price) | annualised 20d 23.1%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 136.63M | fund size: 22.86B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Palantir Technologies stock: Is PLTR underperforming the technology sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc096444dfdbd85afcacc10b983&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fpalantir-technologies-stock-is-pltr-underperforming-the-technology-sector%2far-AA2kcpmj&c=1164673133149038408&mkt=en-us)  
  <sub>Barchart on MSN, 10h ago</sub>  
  Palantir Technologies Inc. (PLTR), with a market capitalization of approximately $497.5 billion, is a U.S.-based software company that develops data integration, analytics, and AI platforms.
- [Should you invest in the First Trust NASDAQ-100-Technology Sector Index Fund (QTEC)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc096444dfdbd85afcacc10b983&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftechnology%2fshould-you-invest-in-the-first-trust-nasdaq-100-technology-sector-index-fund-qtec%2far-AA2kcofx&c=4006693482785692960&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Looking for broad exposure to the Technology - Broad segment of the equity market? You should consider the First Trust NASDAQ-100-Technology Sector Index Fund (QTEC), a passively managed exchange ...
- [Navitas Semiconductor retreats 9% alongside semiconductor peers’ declines](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc096444dfdbd85afcacc10b983&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685910-navitas-semiconductor-retreats-9-percent-alongside-semiconductor-peers-declines&c=15384396092712864333&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  Navitas Semiconductor falls 9% amid an XLK drop of just over 2% and peer losses of almost 4% to just over 5%, after rising 13% over five days.
- [Qnity Electronics retreats 5% as technology stocks pull back](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc096444dfdbd85afcacc10b983&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685896-qnity-electronics-retreats-5-percent-as-technology-stocks-pull-back&c=12691626864438140736&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  Qnity Electronics fell 5% alongside XLK's almost 3% drop and QQQ's almost 2% loss; shares had risen almost 11% over the prior month.
- [State Street Technology Select Sector SPDR ETF (XLK)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddc096444dfdbd85afcacc10b983&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLK%2fseasonality%2f&c=7245594228584087693&mkt=en-us)  
  <sub>Yahoo Finance, 16h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 165.10 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 160.47 (+2.9%), 50d 170.12 (-2.9%), 200d 173.43 (-4.8%); 50d below 200d
Momentum: RSI(14) 51.5 | MACD -1.376 vs signal -3.253 (histogram 1.878)
Returns: 1d -2.1% | 5d +8.6% | 1m +10.8% | 3m -15.5%
52-week range: 127.50 - 202.00 (now 50.5% of the way up)
Volatility: ATR(14) 5.46 (3.3% of price) | annualised 20d 40.3%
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
Weighted price target: +32.4% above the current prices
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
Share count change: 1 week: -7.4% (-8.77B) over 7d | 1 month: -9.9% (-12.07B) over 32d | 3 months: +6.7% (6.94B) over 90d
Shares outstanding: 665.30M | fund size: 109.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Consumer Staples Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddcfd8aa4618aee3524cf8d34da9&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-consumer-staples-select-sector-spdr-etf-us81369y3080&c=16616874451488262208&mkt=en-us)  
  <sub>Insider, 15h ago</sub>  
  Live State Street Consumer Staples Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Costco Or Coca-Cola Stock? 47x Vs 27x Profit](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddcfd8aa4618aee3524cf8d34da9&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fcostco-coca-cola-stock-47x-151024624.html&c=13480482521127820174&mkt=en-us)  
  <sub>Yahoo Finance, 32h ago</sub>  
  At the December 18 close, Costco cost 47.4 times its last 12 months of profit and Coca-Cola 27.5 times, even though Costco looks far cheaper on sales, at 1.5 times against 7.9. Costco keeps only a few ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 88.26 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 90.35 (-2.3%), 50d 89.74 (-1.7%), 200d 85.27 (+3.5%); 50d above 200d
Momentum: RSI(14) 43.6 | MACD -0.579 vs signal -0.136 (histogram -0.443)
Returns: 1d +1.1% | 5d +0.4% | 1m -2.4% | 3m +7.1%
52-week range: 76.62 - 92.68 (now 72.5% of the way up)
Volatility: ATR(14) 1.47 (1.7% of price) | annualised 20d 17.0%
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
Weighted price target: +8.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 210.17M | fund size: 18.55B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [2027 Sector Market Outlook: Why I Like Nuclear And Utilities Best](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd190054fef88b70f53a1b95700&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979698-2027-sector-outlook-why-i-like-nuclear-and-utilities-best&c=13257442611649189007&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  The aging AI trade and a 20% Nasdaq 100 correction point to a more selective sector and stock picker's market in 2027. Utilities are my top pick: AI power demand, particularly nuclear, could drive ...
- [State Street Utilities Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd190054fef88b70f53a1b95700&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-utilities-select-sector-spdr-etf-us81369y8865&c=2952486274783004614&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live State Street Utilities Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Constellation Energy, Chesapeake utilities among four top-rated utilities dividend stocks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd190054fef88b70f53a1b95700&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685881-constellation-energy-chesapeake-utilities-among-four-top-rated-utilities-dividend-stocks&c=6999676836572297453&mkt=en-us)  
  <sub>Seeking Alpha, 29h ago</sub>  
  Seeking Alpha gives Atmos Energy, American States Water, Constellation Energy and Chesapeake B+ dividend growth grades.
- [State Street Utilities Select Sector SPDR Premium Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddd190054fef88b70f53a1b95700&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fxlui&c=16712594523643417219&mkt=en-us)  
  <sub>Barron's, 26h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.29 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 43.29 (+0.0%), 50d 43.10 (+0.5%), 200d 44.03 (-1.7%); 50d below 200d
Momentum: RSI(14) 52.4 | MACD -0.147 vs signal -0.091 (histogram -0.056)
Returns: 1d +1.1% | 5d +3.4% | 1m +1.4% | 3m +8.9%
52-week range: 39.25 - 47.73 (now 47.7% of the way up)
Volatility: ATR(14) 0.63 (1.5% of price) | annualised 20d 16.5%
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
Weighted price target: +11.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 163.27M | fund size: 7.07B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Health Care Select Sector SPDR ETF (XLV)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bddbcf03340f29ed1659a8dc765c4&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLV%2fseasonality%2f&c=913410627063503730&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 179.62 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 181.30 (-0.9%), 50d 181.70 (-1.1%), 200d 163.43 (+9.9%); 50d above 200d
Momentum: RSI(14) 47.5 | MACD -1.126 vs signal -0.677 (histogram -0.449)
Returns: 1d +0.9% | 5d +2.1% | 1m +1.3% | 3m +6.4%
52-week range: 142.84 - 189.66 (now 78.6% of the way up)
Volatility: ATR(14) 3.01 (1.7% of price) | annualised 20d 18.8%
Volume: 0.07x the 20-day average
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
Weighted price target: +15.8% above the current prices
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
Share count change: 1 week: +0.4% (170.04M) over 7d | 1 month: -3.7% (-1.85B) over 32d | 3 months: +2.5% (1.17B) over 90d
Shares outstanding: 266.40M | fund size: 47.85B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 117.96 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 117.54 (+0.4%), 50d 116.94 (+0.9%), 200d 115.46 (+2.2%); 50d above 200d
Momentum: RSI(14) 53.3 | MACD -0.268 vs signal -0.270 (histogram 0.002)
Returns: 1d +0.4% | 5d +3.8% | 1m +4.9% | 3m +6.6%
52-week range: 105.66 - 124.52 (now 65.2% of the way up)
Volatility: ATR(14) 2.18 (1.8% of price) | annualised 20d 18.6%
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
Weighted price target: +13.0% above the current prices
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
Share count change: 1 week: +0.1% (17.70M) over 7d | 1 month: +3.5% (798.70M) over 32d | 3 months: -1.3% (-317.61M) over 90d
Shares outstanding: 200.07M | fund size: 23.60B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 6 headline(s), none naming XLY)

## Commodities

### Sugar (CANE) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.78 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 10.82 (-0.4%), 50d 11.19 (-3.7%), 200d 10.50 (+2.7%); 50d above 200d
Momentum: RSI(14) 47.7 | MACD -0.105 vs signal -0.135 (histogram 0.030)
Returns: 1d +0.7% | 5d +2.5% | 1m +5.4% | 3m -5.2%
52-week range: 9.02 - 12.47 (now 51.1% of the way up)
Volatility: ATR(14) 0.18 (1.6% of price) | annualised 20d 24.3%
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
Cost of holding this fund instead of sugar itself: -5.9% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -5.2%, commodity +0.6%, gap -5.7% | 6 months: fund +15.9%, commodity +30.5%, gap -14.6% | 12 months: fund +12.1%, commodity +17.9%, gap -5.9%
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
Share count change: 1 week: -0.4% (-139.35K) over 7d | 1 month: -36.0% (-22.06M) over 32d | 3 months: -30.1% (-16.91M) over 90d
Shares outstanding: 3.65M | fund size: 39.30M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming CANE)

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 16.96 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 17.11 (-0.9%), 50d 17.34 (-2.2%), 200d 18.10 (-6.3%); 50d below 200d
Momentum: RSI(14) 45.2 | MACD -0.158 vs signal -0.168 (histogram 0.010)
Returns: 1d -0.8% | 5d +1.0% | 1m +0.4% | 3m -14.2%
52-week range: 16.47 - 20.29 (now 12.8% of the way up)
Volatility: ATR(14) 0.23 (1.3% of price) | annualised 20d 15.5%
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
Cost of holding this fund instead of corn itself: -3.8% a year -- a steady drag
Measured: 3 months: fund -14.2%, commodity -16.0%, gap +1.8% | 6 months: fund +2.0%, commodity +6.9%, gap -4.8% | 12 months: fund -4.7%, commodity -0.8%, gap -3.8%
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
Share count change: 1 week: +0.6% (757.73K) over 7d | 1 month: +28.1% (29.89M) over 32d | 3 months: -1.5% (-2.08M) over 90d
Shares outstanding: 8.05M | fund size: 136.46M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 8 headline(s), none naming CORN)

### Copper (CPER) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Chile files criminal complaint against Anglo American execs over copper mine spill](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde1098234769a82f0bdbf396cf8b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fchile-files-criminal-complaint-against-anglo-american-execs-over-copper-mine-spill%2far-AA2k9Hl8&c=10540930652161610868&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 23h ago</sub>  
  A Chilean government agency said Tuesday it filed criminal charges against two senior executives of Anglo American's (AAUKF) (NGLOY) local subsidiary, as public anger mounts over spills of ...
- [Copper vs. Gold & Silver: Which Metal Wins the AI Boom? ETFs at Play](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde1098234769a82f0bdbf396cf8b&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fCOPP-Q%2fpressreleases%2f2261071%2fcopper-vs-gold-silver-which-metal-wins-the-ai-boom-etfs-at-play%2f&c=16931768553747581047&mkt=en-us)  
  <sub>The Globe and Mail, 13h ago</sub>  
  Detailed price information for Sprott Copper Miners ETF (COPP-Q) from The Globe and Mail including charting and trades.
- [Copper Fundamentals Remain Mixed](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde1098234769a82f0bdbf396cf8b&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979844-copper-fundamentals-remain-mixed&c=8387440653217428343&mkt=en-us)  
  <sub>Seeking Alpha, 20h ago</sub>  
  China's copper demand is slowing as its installed base exceeds modeled needs. Read why Goehring & Rozencwajg remains bearish on copper.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.29 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 32.76 (-1.4%), 50d 35.90 (-10.0%), 200d 37.59 (-14.1%); 50d below 200d
Momentum: RSI(14) 39.0 | MACD -0.988 vs signal -1.157 (histogram 0.169)
Returns: 1d -1.1% | 5d +2.5% | 1m -1.9% | 3m -20.5%
52-week range: 31.47 - 41.43 (now 8.3% of the way up)
Volatility: ATR(14) 0.68 (2.1% of price) | annualised 20d 28.4%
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
Cost of holding this fund instead of copper itself: -3.8% a year -- a steady drag
Measured: 3 months: fund -20.5%, commodity -19.2%, gap -1.3% | 6 months: fund -11.1%, commodity -10.5%, gap -0.5% | 12 months: fund -3.9%, commodity -0.1%, gap -3.8%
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
Share count change: 1 week: -3.2% (-15.95M) over 7d | 1 month: -23.8% (-150.03M) over 32d | 3 months: -19.4% (-116.17M) over 90d
Shares outstanding: 14.91M | fund size: 481.51M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold: The End Of Speculative Trading And An Opportunity For Long-Term Holders](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0cc06241a3bc342423c0dad94e&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979762-gold-end-of-speculative-trading-and-opportunity-for-long-term-holders&c=11338975511046993823&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  With less speculative trading of gold and a potential U-turn by the Fed in 2027 the conditions for long-term investors in precious metals have improved.
- [Weekly ETF flows: Eight of 11 sectors record outflows; gold leads inflows](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0cc06241a3bc342423c0dad94e&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685936-weekly-etf-flows-eight-of-11-sectors-record-outflows-gold-leads-inflows&c=17996406416361748314&mkt=en-us)  
  <sub>Seeking Alpha, 26h ago</sub>  
  For the week ending Dec. 18, SPDR S&P 500 Trust saw $5.5B in outflows as its price rose 3.13%; SPDR Gold Shares drew $668.67M.
- [Gold ETF or gold IRA? A $100,000 side-by-side for a 63-year-old](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0cc06241a3bc342423c0dad94e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fother%2fgold-etf-or-gold-ira-a-100-000-side-by-side-for-a-63-year-old%2far-AA2k7UtR&c=12129240359355576951&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 32h ago</sub>  
  Quick ReadGLD in an existing IRA suits most 63-year-olds: one 0.4% fee, quick sales and simple RMDs beat a Gold IRA's stacked costs.A Gold IRA piles on dealer markup, custodian fees and storage fees, ...
- [Gold price today, Wednesday, December 23, 2026: Gold experts weigh in on next year after a disappointing 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0cc06241a3bc342423c0dad94e&url=https%3a%2f%2ffinance.yahoo.com%2fpersonal-finance%2finvesting%2farticle%2fgold-price-today-wednesday-december-23-2026-gold-experts-weigh-in-on-next-year-after-a-disappointing-2026-122519705.html&c=13728859012413099328&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Gold February futures opened at $3,616.10 per troy ounce on Wednesday, December 23, 2026, down 0.5% from Tuesday's open. Gold prices are moving slightly upward this morning to $3,619.70 at 7:17 a.m.
- [Gold could stage a comeback in 2027 despite two Fed rate hikes, says Standard Chartered’s Suki Cooper](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0cc06241a3bc342423c0dad94e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fgold-could-stage-a-comeback-in-2027-despite-two-fed-rate-hikes-says-standard-chartered-s-suki-cooper%2far-AA2kbfF5&c=12973332278157488190&mkt=en-us)  
  <sub>Stocktwits on MSN, 15h ago</sub>  
  While Cooper sees risks of liquidity needs pressuring gold prices in the near term, she added that markets have already priced in the Federal Reserve’s hawkish stance. ・Global gold prices in 2026 have ...
- [Gold Investors Face an Unexpected Inflation Twist](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0cc06241a3bc342423c0dad94e&url=https%3a%2f%2fuk.finance.yahoo.com%2fnews%2fgold-investors-face-unexpected-inflation-142134600.html&c=12172301735545503457&mkt=en-us)  
  <sub>Yahoo Finance UK, 13h ago</sub>  
  Gold investors are facing an uncomfortable reality heading into 2027: rising inflation fears are hurting the precious metal instead of helping it. Spot gold slipped below $3,600 an ounce, trading near ...
- [GLD NTA 22-12-2026 $3.55033](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0cc06241a3bc342423c0dad94e&url=https%3a%2f%2fwww.nzx.com%2fannouncements%2f486141&c=2509025261413851379&mkt=en-us)  
  <sub>NZX, New Zealand's Exchange, 31h ago</sub>  
  Wednesday, 23 December 2026 NTA & Allotment Notice Smartshares Ltd would like to report the Net Tangible Assets (NTA) and Units on Issue for each ETF in the Smart Exchange Traded Funds as at 22 ...
- [Gold Plunges 16% This Year, but UBS and TD Securities Still Bet on a Return to $5,000 Next Year](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0cc06241a3bc342423c0dad94e&url=https%3a%2f%2ffinance.biggo.com%2fnews%2fe68be6ac-fbf0-433c-b281-7b2c51be0b56&c=10925972427990258884&mkt=en-us)  
  <sub>finance.biggo, 19h ago</sub>  
  International gold prices opened high and fell low this year, plunging about 30% from the record closing high of $5,354 on January 29, with ...
- [Gold Price Today on December 22, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0cc06241a3bc342423c0dad94e&url=https%3a%2f%2fwww.usatoday.com%2fstory%2fmoney%2finvesting%2f2026%2f12%2f22%2fgold-price-on-december-22-2026%2f93344391007%2f&c=16592651512821911500&mkt=en-us)  
  <sub>USA TODAY, 26h ago</sub>  
  As of December 22, 2026, the price of gold is $3,588.60 per ounce. See updated daily gold price, historical gold price charts, percentage changes and gold trends at USA TODAY Money.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 328.38 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 337.01 (-2.6%), 50d 353.52 (-7.1%), 200d 392.03 (-16.2%); 50d below 200d
Momentum: RSI(14) 39.1 | MACD -5.384 vs signal -5.452 (histogram 0.068)
Returns: 1d -0.9% | 5d -3.2% | 1m +1.7% | 3m -16.4%
52-week range: 322.87 - 495.90 (now 3.2% of the way up)
Volatility: ATR(14) 6.93 (2.1% of price) | annualised 20d 26.5%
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
Cost of holding this fund instead of gold itself: 1.7% a year -- the roll has been paying this fund
Measured: 3 months: fund -16.4%, commodity -16.2%, gap -0.2% | 6 months: fund -10.3%, commodity -11.0%, gap +0.7% | 12 months: fund -17.7%, commodity -19.4%, gap +1.7%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 260.30M | fund size: 85.48B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [When Will We Favor Gold Again?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0ee2a74485b90b472110ad0568&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979843-when-will-we-favor-gold-again&c=15766304893023875816&mkt=en-us)  
  <sub>Seeking Alpha, 20h ago</sub>  
  Gold and silver face further downside as Western ETFs and futures traders remain bullish. Read why G&R thinks it's still too early to buy precious metals.
- [白银ETF-iShares收跌1.27%，成交额5.56亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde0ee2a74485b90b472110ad0568&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-23%2fdetail-inkfafth0686824.d.html%3fvt%3d4&c=2726726859578615799&mkt=en-us)  
  <sub>新浪财经, 11h ago</sub>  
  12月23日，白银ETF-iShares（SLV）收跌1.27%，报37.42美元，成交额5.56亿美元，市值205.98亿美元。行情数据• 开盘价：37.13美元• 最高价：37.64美元• 最低价：37.02美元• 成交量：1490.63万股• 换手率：2 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 37.02 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 39.23 (-5.6%), 50d 43.75 (-15.4%), 200d 57.28 (-35.4%); 50d below 200d
Momentum: RSI(14) 36.8 | MACD -1.605 vs signal -1.701 (histogram 0.095)
Returns: 1d -2.3% | 5d -4.0% | 1m +0.1% | 3m -36.3%
52-week range: 36.84 - 105.60 (now 0.3% of the way up)
Volatility: ATR(14) 1.52 (4.1% of price) | annualised 20d 53.0%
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
Cost of holding this fund instead of silver itself: 0.3% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -36.3%, commodity -35.3%, gap -1.1% | 6 months: fund -28.5%, commodity -29.6%, gap +1.1% | 12 months: fund -39.2%, commodity -39.5%, gap +0.3%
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
Share count change: 1 week: -1.1% (-222.12M) over 7d | 1 month: -8.9% (-2.04B) over 32d | 3 months: -3.1% (-666.00M) over 90d
Shares outstanding: 564.91M | fund size: 20.91B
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
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.67 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 26.37 (+1.1%), 50d 26.21 (+1.7%), 200d 25.65 (+4.0%); 50d above 200d
Momentum: RSI(14) 55.7 | MACD 0.127 vs signal 0.058 (histogram 0.069)
Returns: 1d -1.8% | 5d +2.9% | 1m +4.3% | 3m -4.7%
52-week range: 21.71 - 28.14 (now 77.1% of the way up)
Volatility: ATR(14) 0.31 (1.2% of price) | annualised 20d 16.6%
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
Cost of holding this fund instead of soybeans itself: 0.4% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -4.7%, commodity -3.5%, gap -1.3% | 6 months: fund +10.7%, commodity +12.8%, gap -2.1% | 12 months: fund +21.1%, commodity +20.7%, gap +0.4%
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
Share count change: 1 week: -0.8% (-305.69K) over 7d | 1 month: -7.4% (-3.03M) over 32d | 3 months: -13.5% (-5.95M) over 90d
Shares outstanding: 1.43M | fund size: 38.03M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming SOYB)

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [United States Natural Gas Fund, LP (UNG)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde15864c44ae8b81eca6d29c182b&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fUNG%2fseasonality%2f&c=14656683815309697402&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.31 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 10.33 (-0.2%), 50d 10.14 (+1.7%), 200d 10.74 (-4.1%); 50d below 200d
Momentum: RSI(14) 49.7 | MACD 0.095 vs signal 0.134 (histogram -0.039)
Returns: 1d +1.3% | 5d -5.0% | 1m -2.4% | 3m -5.2%
52-week range: 9.00 - 16.90 (now 16.5% of the way up)
Volatility: ATR(14) 0.42 (4.0% of price) | annualised 20d 56.8%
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
Cost of holding this fund instead of natural gas itself: 4.3% a year -- the roll has been paying this fund
Measured: 3 months: fund -5.2%, commodity -3.5%, gap -1.7% | 6 months: fund -12.1%, commodity -4.8%, gap -7.4% | 12 months: fund -15.5%, commodity -19.7%, gap +4.3%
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
Share count change: 1 week: +8.3% (35.29M) over 7d | 1 month: -8.5% (-42.64M) over 32d | 3 months: -20.7% (-120.25M) over 90d
Shares outstanding: 44.65M | fund size: 460.12M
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
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 137.39 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 136.53 (+0.6%), 50d 146.10 (-6.0%), 200d 134.70 (+2.0%); 50d above 200d
Momentum: RSI(14) 48.6 | MACD -2.448 vs signal -3.278 (histogram 0.831)
Returns: 1d -0.4% | 5d +7.8% | 1m -1.6% | 3m -7.7%
52-week range: 67.79 - 169.53 (now 68.4% of the way up)
Volatility: ATR(14) 3.88 (2.8% of price) | annualised 20d 39.1%
Volume: 0.37x the 20-day average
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
Share count change: 1 week: -5.0% (-101.92M) over 7d | 1 month: -0.9% (-17.20M) over 32d | 3 months: +10.2% (179.06M) over 90d
Shares outstanding: 14.08M | fund size: 1.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming USO)

### Wheat (WEAT) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Teucrium 2x Daily Wheat ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2bde1d31eb4926aa29c12698c052dd&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fteucrium-2x-daily-wheat-etf-us53656g2820&c=2204406895958917261&mkt=en-us)  
  <sub>Business Insider, 30h ago</sub>  
  Latest quote: 12.93-0.47 (-3.51%) No data available Try again later Snapshot Updated Dec 22, 2026 12:03:01 PM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.06 on the week) | 5-year 4.87% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.17 on the week)
Yield curve, 10-year minus 3-month: +0.68 points -- upward sloping (normal)
US dollar index: 106.40 (+0.68 on the week)
Volatility (VIX): 17.36 (-8.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.10 (bar of 2026-12-23), from 501 daily bars
Trend: vs 20d SMA 20.81 (-3.4%), 50d 21.78 (-7.7%), 200d 23.54 (-14.6%); 50d below 200d
Momentum: RSI(14) 33.3 | MACD -0.521 vs signal -0.517 (histogram -0.004)
Returns: 1d -1.2% | 5d -1.3% | 1m -6.3% | 3m -21.7%
52-week range: 19.88 - 28.00 (now 2.7% of the way up)
Volatility: ATR(14) 0.35 (1.7% of price) | annualised 20d 15.9%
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
Cost of holding this fund instead of wheat itself: -5.8% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -21.7%, commodity -22.4%, gap +0.7% | 6 months: fund -10.1%, commodity -7.1%, gap -3.0% | 12 months: fund +0.6%, commodity +6.5%, gap -5.8%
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
Share count change: 1 week: +0.9% (1.95M) over 7d | 1 month: -3.8% (-8.29M) over 32d | 3 months: -23.8% (-66.09M) over 90d
Shares outstanding: 10.51M | fund size: 211.28M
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

