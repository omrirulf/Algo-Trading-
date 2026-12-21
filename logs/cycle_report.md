# Daily report

**21 Dec 2026, 16:44 Israel time (14:44 UTC)** · 80 names checked · 0 traded · 73 with a problem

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
| Argentina (ARGT) · Sector or country | **Stop raised.** At +0.27R, following the price. Stop-loss raised 68.07 → 69.31. |
| ASML (ASML) · Company | **Stop raised.** At +0.67R, following the price. Stop-loss raised 1282.41 → 1288.35. |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +2.74R, following the price. Stop-loss raised 785.92 → 814.88. |
| India (INDA) · Sector or country | **Stop raised.** At +0.26R, following the price. Stop-loss raised 53.73 → 53.47. |
| US media and communication (XLC) · Sector or country | **Stop raised.** At +2.31R, following the price. Stop-loss raised 107.35 → 110.95. |
| HDFC Bank (HDB) · Company | **Holding.** +4.74R, holding 51 shares. Stop-loss 27.66. |
| Royal Bank of Canada (RY) · Company | **Holding.** +1.29R, holding 1 shares. Stop-loss 184.05. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML reports transactions and completion of its current share buyback program](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6e70a142aeaaa8c475b4203b8b&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fasml-reports-transactions-completion-current-130000860.html&c=13293364346667286031&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  ASML reports transactions and completion of its current share buyback program VELDHOVEN, the Netherlands – ASML Holding N.V. (ASML) reports the following transactions, conducted under ASML's current ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,405.21 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 1,332.09 (+5.5%), 50d 1,459.76 (-3.7%), 200d 1,591.75 (-11.7%); 50d below 200d
Momentum: RSI(14) 52.8 | MACD -22.122 vs signal -45.013 (histogram 22.891)
Returns: 1d -2.0% | 5d +10.5% | 1m +3.6% | 3m -19.6%
52-week range: 1,056.02 - 1,989.44 (now 37.4% of the way up)
Volatility: ATR(14) 58.23 (4.1% of price) | annualised 20d 58.2%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 541.58B
Valuation: trailing P/E 34.68 | forward P/E 21.95 | P/B 1,206.55 | PEG n/a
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
Price target: mean 1,968.64 (+40.1% vs last close), range 829.02 - 2,816.72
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

- [CAT stock alert: Barclays says Caterpillar’s 28% selloff is a massive buying opportunity](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a77813d45298a9336b633284b05&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fcat-stock-alert-barclays-says-caterpillar-s-28-selloff-is-a-massive-buying-opportunity%2far-AA2k35hx&c=13887323309104184414&mkt=en-us)  
  <sub>Barchart on MSN, 10h ago</sub>  
  Wall Street just gave Caterpillar (CAT) investors a reason to reconsider the recent selloff. On Thursday, Barclays upgraded CAT stock to “Overweight,” stating that maybe the market went too far in ...
- [Who Is Adir Shiffman? The Catapult (ASX:CAT) Chair Whose Cyber-Risk Comments Drew a Crowd](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a77813d45298a9336b633284b05&url=https%3a%2f%2fkalkine.com.au%2fnews%2ftechnology%2fwho-is-adir-shiffman-the-catapult-asxcat-chair-whose-cyber-risk-comments-drew-a-crowd&c=13080915431586003587&mkt=en-us)  
  <sub>kalkine, 17h ago</sub>  
  Catapult identifies Dr Adir Shiffman as its executive chairman with extensive experience in technology businesses and corporate leadership. Shiffman established and sold several technology ventures, ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 576.63 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 560.45 (+2.9%), 50d 612.95 (-5.9%), 200d 785.43 (-26.6%); 50d below 200d
Momentum: RSI(14) 50.5 | MACD -13.875 vs signal -20.503 (histogram 6.628)
Returns: 1d +1.0% | 5d +8.3% | 1m +7.3% | 3m -28.6%
52-week range: 510.45 - 1,064.90 (now 11.9% of the way up)
Volatility: ATR(14) 21.99 (3.8% of price) | annualised 20d 49.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 263.86B
Valuation: trailing P/E 22.57 | forward P/E 17.91 | P/B 12.28 | PEG n/a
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
Price target: mean 774.76 (+34.4% vs last close), range 575.00 - 1,013.00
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 865.91 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 751.88 (+15.2%), 50d 736.16 (+17.6%), 200d 785.07 (+10.3%); 50d below 200d
Momentum: RSI(14) 75.8 | MACD 36.115 vs signal 22.049 (histogram 14.066)
Returns: 1d +2.2% | 5d +8.2% | 1m +27.0% | 3m +16.3%
52-week range: 554.25 - 1,014.33 (now 67.7% of the way up)
Volatility: ATR(14) 25.23 (2.9% of price) | annualised 20d 23.5%
Volume: 0.17x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 40.60B
Valuation: trailing P/E 59.43 | forward P/E 42.51 | P/B 8.88 | PEG n/a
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
Price target: mean 854.83 (-1.3% vs last close), range 739.00 - 945.00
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

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming ESLT)

### Alphabet (Google) (GOOGL) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why Is Google Stock Rising in Premarket Trading Today, December 21?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6f26204794af7de62263c342c4&url=https%3a%2f%2fwww.tipranks.com%2fnews%2fwhy-is-google-stock-rising-in-premarket-trading-today-december-21&c=2751913881720740468&mkt=en-us)  
  <sub>TipRanks, 10h ago</sub>  
  Alphabet ($GOOGL) stock is up about 4% in premarket trading on Monday, December 21, trading near $293.0, compared with Friday’s close of $282.49. The move follows ...
- [Google Stock Has A History Of Big Comebacks. Will AI Spoil The Party?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6f26204794af7de62263c342c4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fgoogle-stock-has-a-history-of-big-comebacks-will-ai-spoil-the-party%2far-AA2k2Sx3&c=4852053418785007187&mkt=en-us)  
  <sub>Investor's Business Daily on MSN, 10h ago</sub>  
  Google stock has retreated 10% in 2026 but historically has rebounded strongly following a year when it finished negative.
- [Alphabet Stock Has Had a Volatile Ride in 2026. Here Are 3 Takeaways Before 2027.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6f26204794af7de62263c342c4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2falphabet-stock-has-had-a-volatile-ride-in-2026-here-are-3-takeaways-before-2027%2far-AA2k3miw&c=5356523039845820320&mkt=en-us)  
  <sub>The Motley Fool on MSN, 9h ago</sub>  
  Alphabet's stock has been volatile in 2026, with investors weighing its strong business performance against rising AI spending and uncertainty about the future of Google Search.
- [Alphabet Inc. Class A Common Stock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6f26204794af7de62263c342c4&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2fgoogl-stock&c=5687806610981663614&mkt=en-us)  
  <sub>Business Insider, 8h ago</sub>  
  Latest quote: 293.06 +10.57 (+3.74%) No data available Try again later Alphabet is a holding company that wholly owns internet giant Google. The California-based company derives slightly more than ...
- [Amazon’s Retail Business Could Be Hiding a Much More Valuable Stock Story](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6f26204794af7de62263c342c4&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f21%2famazons-retail-business-could-be-hiding-a-much-more-valuable-stock-story%2f&c=2183384268826017705&mkt=en-us)  
  <sub>24/7 Wall St., 10h ago</sub>  
  Online Stores barely grew last quarter, yet another side of Amazon is racing ahead at a pace that rivals Microsoft and Google can't ignore. One bet could decide whether today's premium multiple holds ...
- [Dow Futures Slip, S&P 500, Nasdaq Futures Climb Overnight After Winning Week On Wall Street — ANT, META, GOOGL, AMZN Stocks In Focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6f26204794af7de62263c342c4&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fdow-futures-slip-p-500-040133927.html&c=4474953892086263074&mkt=en-us)  
  <sub>Yahoo Finance, 19h ago</sub>  
  Last week, U.S. markets turned green, with the Nasdaq Composite surging 5.51%, while the S&P 500 gained 3.33% and the Dow added more than 1%.
- [Amazon and Google Now Own About $575 Billion of Anthropic Stock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6f26204794af7de62263c342c4&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2famazon-google-now-own-575-153830228.html&c=18154829636400446576&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  Amazon's profit line is leaning on a stock it doesn't control, and the gains may be flattering more than its core business. Before the next earnings report, one number will show whether the strength ...
- [Paul Isaac warns of AI valuation excesses, flags Nvidia risks while eyeing opportunities in Amazon, Alphabet, energy and gold stocks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6f26204794af7de62263c342c4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fpaul-isaac-warns-of-ai-valuation-excesses-flags-nvidia-risks-while-eyeing-opportunities-in-amazon-alphabet-energy-and-gold-stocks%2far-AA2k1tZm&c=10269208335119333313&mkt=en-us)  
  <sub>Stocktwits on MSN, 16h ago</sub>  
  Isaac said that while valuations of some of the biggest companies are not as stretched, there is clearly a “gold rush mentality” surrounding AI. ・The hedge fund investor raised concerns about Nvidia, ...
- [Leverage Shares 2X Long GOOGL Daily ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6f26204794af7de62263c342c4&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fgool&c=4490205128856668450&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live Leverage Shares 2X Long GOOGL Daily ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 294.30 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 281.03 (+4.7%), 50d 296.34 (-0.7%), 200d 334.17 (-11.9%); 50d below 200d
Momentum: RSI(14) 56.4 | MACD -4.190 vs signal -6.308 (histogram 2.118)
Returns: 1d +4.2% | 5d +10.4% | 1m +7.9% | 3m -16.2%
52-week range: 262.57 - 402.62 (now 22.7% of the way up)
Volatility: ATR(14) 10.34 (3.5% of price) | annualised 20d 48.5%
Volume: 0.18x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.61T
Valuation: trailing P/E 15.21 | forward P/E 19.09 | P/B 5.48 | PEG n/a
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
Price target: mean 391.43 (+33.0% vs last close), range 300.00 - 500.00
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

- [HDFC Bank Q3 results approval scheduled for January 16](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a738e1b4d7db86cf0dec4f13684&url=https%3a%2f%2faskfuzz.ai%2fdiscover%2fnews%2fcompanies%2fhdfc-bank-q3-results-approval-scheduled-for-january-16&c=13198898926323659172&mkt=en-us)  
  <sub>askfuzz.ai, 11h ago</sub>  
  HDFC Bank has scheduled its Q3 FY27 board meeting for January 16, 2027, to approve unaudited financial results for the quarter and nine months ending December 31, 2026. The bank has imposed a ...
- [HDFC Bank shares dip after flat opening; down 0.39% weekly](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a738e1b4d7db86cf0dec4f13684&url=https%3a%2f%2fwww.thehindubusinessline.com%2fmarkets%2fstock-markets%2fhdfc-bank-shares-slip-after-flat-opening%2farticle71840199.ece&c=12697776331622683777&mkt=en-us)  
  <sub>The Hindu BusinessLine, 11h ago</sub>  
  HDFC Bank shares dip after flat opening; down 0.39% weekly, with recent gains, high intraday move, and notable trading values.
- [HDFC Bank shares dip amid active trading and mixed performance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a738e1b4d7db86cf0dec4f13684&url=https%3a%2f%2fwww.newsbytesapp.com%2fnews%2fbusiness%2fhdfc-bank-shares-dip-amid-active-trading-and-mixed-performance%2ftldr&c=9880322528757714554&mkt=en-us)  
  <sub>NewsBytes, 11h ago</sub>  
  HDFC Bank shares declined after a flat opening, trading at ₹871.90 on the NSE, with a market capitalisation of ₹13.45 lakh crore and an adjusted P/E ratio of 16.65.
- [HDFC Bank Q3 Results: Date, Dividend News, Earnings Call, Share Price History And More](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a738e1b4d7db86cf0dec4f13684&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fhdfc-bank-q3-results-date-dividend-news-earnings-call-share-price-history-and-more%2far-AA2k2xu9&c=17097193520612616078&mkt=en-us)  
  <sub>NDTV Profit on MSN, 10h ago</sub>  
  HDFC Bank Ltd. is scheduled to declare its financial results for the third quarter of the financial year 2026-27 on Saturday, January 16, 2027.
- [HDFC Bank Q3 Results: Private lender announces quarterly results date – Will it consider an interim dividend?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a738e1b4d7db86cf0dec4f13684&url=https%3a%2f%2fwww.zeebiz.com%2fmarket-news%2fnews-hdfc-bank-q3-results-private-lender-announces-quarterly-results-date-will-it-consider-an-interim-dividend-407425&c=10696049175818085010&mkt=en-us)  
  <sub>Zee Business, 10h ago</sub>  
  HDFC Bank has announced January 16, 2027, as the date for its board meeting to consider and approve the financial results for the December quarter (Q3 FY27).

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.35 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 28.35 (-0.0%), 50d 25.72 (+10.2%), 200d 24.86 (+14.0%); 50d above 200d
Momentum: RSI(14) 58.9 | MACD 0.756 vs signal 0.921 (histogram -0.165)
Returns: 1d -1.0% | 5d -0.9% | 1m +8.0% | 3m +21.1%
52-week range: 21.36 - 36.54 (now 46.0% of the way up)
Volatility: ATR(14) 0.59 (2.1% of price) | annualised 20d 24.2%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 145.87B
Valuation: trailing P/E 18.29 | forward P/E 19.59 | P/B 11.29 | PEG n/a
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

- [JPMorgan Chase’s $32 billion cushion against bad loans](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a705cce4767b28fa7358745a382&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fjpmorgan-chase-s-32-billion-cushion-against-bad-loans%2far-AA2k0zgh&c=1537954583609853480&mkt=en-us)  
  <sub>The Motley Fool on MSN, 19h ago</sub>  
  This financial giant appears ready for a weaker economy, and its reserves are only part of the reason.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 304.41 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 310.74 (-2.0%), 50d 325.90 (-6.6%), 200d 325.78 (-6.6%); 50d above 200d
Momentum: RSI(14) 41.0 | MACD -8.247 vs signal -8.070 (histogram -0.178)
Returns: 1d +0.1% | 5d +3.5% | 1m -4.9% | 3m -10.5%
52-week range: 282.84 - 365.18 (now 26.2% of the way up)
Volatility: ATR(14) 6.97 (2.3% of price) | annualised 20d 23.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 808.39B
Valuation: trailing P/E 12.63 | forward P/E 11.88 | P/B 2.30 | PEG n/a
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
Price target: mean 371.83 (+22.1% vs last close), range 312.00 - 425.00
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

- [Why Eli Lilly stock looks risky and a tough competitor seems to be a better choice](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a74de254ab9ae7497efa5e9486e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fwhy-eli-lilly-stock-looks-risky-and-a-tough-competitor-seems-to-be-a-better-choice%2far-AA2jZLDj&c=4245559163169409019&mkt=en-us)  
  <sub>Barchart on MSN, 27h ago</sub>  
  Pharmaceutical giant Eli Lilly (LLY) has routinely been delivering excellent financial results, primarily driven by its very successful weight-loss drugs. Moreover, LLY recently raised its dividend by ...
- [Eli Lilly’s CEO, David Ricks, just announced great news for investors](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a74de254ab9ae7497efa5e9486e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2feli-lilly-s-ceo-david-ricks-just-announced-great-news-for-investors%2far-AA2k0iri&c=16175183563236732064&mkt=en-us)  
  <sub>The Motley Fool on MSN, 24h ago</sub>  
  The untapped anti-obesity drug market makes for a strong bull case for the stock.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,299.93 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 1,377.03 (-5.6%), 50d 1,353.21 (-3.9%), 200d 1,153.02 (+12.7%); 50d above 200d
Momentum: RSI(14) 35.5 | MACD -11.305 vs signal 2.918 (histogram -14.223)
Returns: 1d -1.1% | 5d -4.7% | 1m -3.8% | 3m +11.1%
52-week range: 851.21 - 1,443.50 (now 75.8% of the way up)
Volatility: ATR(14) 34.61 (2.7% of price) | annualised 20d 23.6%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.16T
Valuation: trailing P/E 42.51 | forward P/E 25.54 | P/B 28.77 | PEG n/a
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
Price target: mean 1,528.23 (+17.6% vs last close), range 960.00 - 1,795.00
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

- [MercadoLibre stock exits two iSTOXX growth indexes](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a7a4e4d43448d60438f067a17d3&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2fmercadolibre-stock-exits-two-istoxx-growth-indexes%2f70692791&c=15915638184345383471&mkt=en-us)  
  <sub>Ad Hoc News, 9h ago</sub>  
  MercadoLibre stock leaves two iSTOXX growth indexes effective Monday. The change follows STOXX's regular review announced on December 14. STOXX removed MercadoLibre from the iSTOXX USA Pure Growth ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,473.74 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 1,468.31 (+0.4%), 50d 1,576.68 (-6.5%), 200d 1,723.73 (-14.5%); 50d below 200d
Momentum: RSI(14) 48.1 | MACD -31.117 vs signal -39.415 (histogram 8.298)
Returns: 1d +1.2% | 5d +3.5% | 1m +8.7% | 3m -19.3%
52-week range: 1,355.00 - 2,295.00 (now 12.6% of the way up)
Volatility: ATR(14) 51.46 (3.5% of price) | annualised 20d 34.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 74.71B
Valuation: trailing P/E 38.89 | forward P/E 28.00 | P/B 9.11 | PEG n/a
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
Price target: mean 2,129.68 (+44.5% vs last close), range 1,600.00 - 2,700.00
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

- [Microsoft Backs OpenAI and Anthropic as Nadella Warns AI Could Cost Everyone More for Cybersecurity](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6cc6794873b774c48a1a221825&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2fai%2farticles%2fmicrosoft-backs-openai-anthropic-nadella-131810289.html&c=17952073376935963540&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Satya Nadella says every smarter AI model quietly raises everyone's defense bill, yet Microsoft profits from the labs building them and just saw its own code breached. Who ends up paying, and can ...
- [AI’s Revenue Math “Would Require a 10% Reduction in Compensation Across the OECD.” Can Microsoft Get There?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6cc6794873b774c48a1a221825&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2fai%2farticles%2fai-revenue-math-require-10-114747126.html&c=17278788132163218334&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  Key TakeawaysThe Economist calculates that AI needs about $3 trillion of revenue a year by 2030 to pay back the data-center build-out. A guest on The Compound and Friends described that as a 10% cut ...
- [Alphabet, Microsoft, Comcast and a consumer cyclical stock on CNBC’s ‘Final Trades’](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6cc6794873b774c48a1a221825&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2falphabet-microsoft-comcast-and-a-consumer-cyclical-stock-on-cnbc-s-final-trades%2far-AA2k39zL&c=127933731037001974&mkt=en-us)  
  <sub>Benzinga on MSN, 10h ago</sub>  
  On CNBC’s “Halftime Report Final Trades,” Bryn Talkington, managing partner of Requisite Capital Management, picked Microsoft Corporation (NASDAQ:MSFT). Citigroup analyst Tyler Radke maintained ...
- [Microsoft’s CEO Asks Whether AI Is ‘Breaking More Things Than We’re Building’](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6cc6794873b774c48a1a221825&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f21%2fmicrosofts-ceo-asks-whether-ai-is-breaking-more-things-than-were-building%2f&c=9319528267074620094&mkt=en-us)  
  <sub>24/7 Wall St., 11h ago</sub>  
  Microsoft CEO Satya Nadella says AI makes cyberattacks easier and he wants frontier labs to change course. Who benefits if his plan wins?
- [Microsoft Stock Attracts $26.6M Bullish Options Bet Amid Recovery Hopes](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6cc6794873b774c48a1a221825&url=https%3a%2f%2fcoinpedia.org%2fcrypto-live-news%2fmicrosoft-stock-attracts-26-6m-bullish-options-bet-amid-recovery-hopes%2f&c=18145242022429908014&mkt=en-us)  
  <sub>Coinpedia, 17h ago</sub>  
  Microsoft (MSFT) is attracting bullish bets after recovering from a sharp decline, with traders purchasing 19,600 February 19 $480 call contracts worth ...
- [Why Is Microsoft (MSFT) Stock Down 19% From Its Record High?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6cc6794873b774c48a1a221825&url=https%3a%2f%2ftheoptimist.news%2fmicrosoft-stock-price-forecast%2f&c=8656012927411774233&mkt=en-us)  
  <sub>theoptimist.news, 27h ago</sub>  
  Microsoft (MSFT) sits 19% below its 52-week high at $452.15. See why Citi cut to $650, OpenAI $50B risk, Outlook outage & Jan. 27 earnings.
- [Satya Nadella sold $285 million in Microsoft shares before Washington's 7% tax kicked in: What's their value today?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6cc6794873b774c48a1a221825&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fsatya-nadella-sold-285-million-in-microsoft-shares-before-washingtons-7-tax-kicked-in-whats-their-value-today%2far-AA2jZsXD&c=11047949435673300403&mkt=en-us)  
  <sub>Live Mint on MSN, 29h ago</sub>  
  Microsoft CEO sold 838,584 shares in November 2021, weeks before Washington introduced its 7% capital gains tax. The same transaction could attract a tax bill of up to $28 million under the state's cu ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 460.86 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 461.38 (-0.1%), 50d 500.35 (-7.9%), 200d 449.65 (+2.5%); 50d above 200d
Momentum: RSI(14) 46.9 | MACD -17.243 vs signal -18.570 (histogram 1.327)
Returns: 1d +1.9% | 5d +7.6% | 1m -7.5% | 3m -7.5%
52-week range: 352.83 - 555.80 (now 53.2% of the way up)
Volatility: ATR(14) 15.26 (3.3% of price) | annualised 20d 38.9%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.42T
Valuation: trailing P/E 24.06 | forward P/E 19.02 | P/B 7.28 | PEG n/a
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
Price target: mean 634.14 (+37.6% vs last close), range 440.00 - 870.00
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

- [Stock market today: Dow rises as Nvidia stock continues to rally; Anthropic falls (live coverage)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6d0ee44823a60fe32d5b037648&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fstock-market-today-dow-rises-as-nvidia-stock-continues-to-rally-anthropic-falls-live-coverage%2far-AA2k34GV&c=9854508220942175982&mkt=en-us)  
  <sub>Investor's Business Daily on MSN, 9h ago</sub>  
  The Dow Jones index rises Monday as Nvidia stock continues to rally. Anthropic stock slides in premarket trading.
- [Nvidia Stock Reclaims $145 After 25% Rebound: Can NVDA Extend Its Rally?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6d0ee44823a60fe32d5b037648&url=https%3a%2f%2fcoinpedia.org%2fstock-market-news%2fnvidia-stock-reclaims-145-after-25-rebound-can-nvda-extend-its-rally%2f&c=3538220578318826869&mkt=en-us)  
  <sub>Coinpedia, 12h ago</sub>  
  Nvidia stock has recovered sharply from its December lows, bringing the $145 level back into focus. The latest update showed NVDA rising more than 3% and ...
- [‘As NVIDIA Goes, Goes the Market,’ Says Suze Orman. NVDA Stock Surged 11% Last Week as Bernstein Touted Its Chip Rental Plan](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6d0ee44823a60fe32d5b037648&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f21%2fas-nvidia-goes-goes-the-market-says-suze-orman-nvda-stock-surged-11-last-week-as-bernstein-touted-its-chip-rental-plan%2f&c=2556499011752390741&mkt=en-us)  
  <sub>24/7 Wall St., 8h ago</sub>  
  Suze Orman sees NVIDIA (NASDAQ:NVDA | NVDA Price Prediction) as the market’s compass, and the chipmaker just gave her plenty to point to. On the December 20 episode of her podcast, Suze Orman’s Women ...
- [Nvidia's $952 billion day leads the year that rewrote the record book for one-day stock swings: Chart of the Day](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6d0ee44823a60fe32d5b037648&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fnvidias-952-billion-day-leads-the-year-that-rewrote-the-record-book-for-one-day-stock-swings-chart-of-the-day%2far-AA2k3DQo&c=6141447353975580802&mkt=en-us)  
  <sub>Yahoo Finance on MSN, 9h ago</sub>  
  From Nvidia to newcomer SpaceX, 2026's biggest stocks swung by record amounts in a single day.
- [Could Nvidia stock double by the end of 2027? Here’s my honest take.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6d0ee44823a60fe32d5b037648&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fcould-nvidia-stock-double-by-the-end-of-2027-here-s-my-honest-take%2far-AA2k2yFy&c=9231860003125661262&mkt=en-us)  
  <sub>The Motley Fool on MSN, 13h ago</sub>  
  Nvidia once was a surefire AI bet.
- [Nvidia stock just added $700 billion in six days, and the bulls have a new argument](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6d0ee44823a60fe32d5b037648&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fnvidia-stock-just-added-700-billion-in-six-days-and-the-bulls-have-a-new-argument%2far-AA2k2Y5i&c=6590955419923903428&mkt=en-us)  
  <sub>Yahoo Finance on MSN, 12h ago</sub>  
  Eyes on a rallying Nvidia stock price.
- [Nvidia (NVDA) Under Fire over Alleged $12 Billion AI Chip Shipments to China](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6d0ee44823a60fe32d5b037648&url=https%3a%2f%2fwww.tipranks.com%2fnews%2fnvidia-nvda-under-fire-over-alleged-12-billion-ai-chip-shipments-to-china&c=17147339055242993026&mkt=en-us)  
  <sub>TipRanks, 12h ago</sub>  
  Nvidia Corporation ($NVDA) is under mounting pressure over its lucrative overseas chip business. A new Wall Street Journal investigation alleges that several of ...
- [Beth Kindig Flags NVDA, AVGO In 2027 AI Race — Here’s Why She Sees AI Networking As A Trickier Bet Than Memory](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a6d0ee44823a60fe32d5b037648&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fbeth-kindig-nvda-avgo-2027-ai-race-ai-networking-trickier-bet-than-memory%2fcNdfzBrRa3T&c=13373629243782412459&mkt=en-us)  
  <sub>Stocktwits, 16h ago</sub>  
  Beth Kindig sees 2027 as a pivotal year for AI networking, with major deployments expected within four to 12 months.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 142.27 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 140.23 (+1.5%), 50d 172.40 (-17.5%), 200d 198.75 (-28.4%); 50d below 200d
Momentum: RSI(14) 46.8 | MACD -10.569 vs signal -13.541 (histogram 2.972)
Returns: 1d +0.7% | 5d +15.1% | 1m -2.5% | 3m -37.8%
52-week range: 119.22 - 239.24 (now 19.2% of the way up)
Volatility: ATR(14) 9.11 (6.4% of price) | annualised 20d 134.0%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.41T
Valuation: trailing P/E 14.91 | forward P/E 8.56 | P/B 12.84 | PEG n/a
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
Price target: mean 231.21 (+62.5% vs last close), range 135.00 - 350.00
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.42 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 40.40 (-4.9%), 50d 39.97 (-3.9%), 200d 42.57 (-9.7%); 50d below 200d
Momentum: RSI(14) 39.2 | MACD -0.306 vs signal -0.028 (histogram -0.278)
Returns: 1d -0.2% | 5d -2.7% | 1m -1.1% | 3m -2.5%
52-week range: 35.29 - 63.98 (now 10.9% of the way up)
Volatility: ATR(14) 1.00 (2.6% of price) | annualised 20d 29.8%
Volume: 0.19x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 169.18B
Valuation: trailing P/E 9.73 | forward P/E 10.94 | P/B 5.18 | PEG n/a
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
Price target: mean 44.94 (+17.0% vs last close), range 38.43 - 62.45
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

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming NVO)

### Procter & Gamble (PG) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Procter & Gamble Stock Is Headed for Its Best Year Since 2019. History Says What the Next Year Usually Brings.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a7be6244076859251d9303b9193&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fprocter-gamble-stock-is-headed-for-its-best-year-since-2019-history-says-what-the-next-year-usually-brings%2far-AA2k29Wm&c=3126135427314080783&mkt=en-us)  
  <sub>The Motley Fool on MSN, 13h ago</sub>  
  The consumer goods giant's stock has usually gone on to rise the following year, but there's a good reason to temper expectations for 2027.
- [Why Is Procter & Gamble (PG) Tracking Influencer Content To Sales?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a7be6244076859251d9303b9193&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fwhy-procter-gamble-pg-tracking-231100577.html&c=14137655535414821356&mkt=en-us)  
  <sub>Yahoo Finance, 24h ago</sub>  
  Procter & Gamble (NYSE:PG) and Walmart are piloting a closed-loop creator measurement program tying influencer content directly to sales. The test connects creator campaigns to both in-store and ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 173.90 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 173.65 (+0.1%), 50d 167.45 (+3.9%), 200d 151.59 (+14.7%); 50d above 200d
Momentum: RSI(14) 57.6 | MACD 1.698 vs signal 2.358 (histogram -0.660)
Returns: 1d -0.2% | 5d +0.7% | 1m +3.6% | 3m +17.3%
52-week range: 138.04 - 177.08 (now 91.9% of the way up)
Volatility: ATR(14) 2.66 (1.5% of price) | annualised 20d 12.1%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 403.06B
Valuation: trailing P/E 25.84 | forward P/E 23.38 | P/B 7.42 | PEG n/a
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
Price target: mean 181.39 (+4.3% vs last close), range 151.00 - 205.00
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

- [Dave McKay of RBC to Speak at RBC Capital Markets 2027 Canadian Bank CEO Conference](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a72f0c140eab6ba4d8d00d9a1fd&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fdave-mckay-rbc-speak-rbc-140100541.html&c=5875308325850771754&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Dave McKay, President and Chief Executive Officer of Royal Bank of Canada (TSX: RY) (NYSE: RY), is scheduled to speak at the RBC Capital Markets Canadian Bank CEO Conference on January 5, 2027 at 8:40 ...
- [Royal Bank of Canada (TSX:RY) Courts Newcomers With an IKEA Home Offer](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a72f0c140eab6ba4d8d00d9a1fd&url=https%3a%2f%2fkalkinemedia.com%2fca%2fstocks%2fvalue%2froyal-bank-of-canada-tsxry-courts-newcomers-with-an-ikea-home-offer&c=2632248451830189&mkt=en-us)  
  <sub>Kalkine Media, 24h ago</sub>  
  RBC and IKEA Canada launched a newcomer offer with capital back on IKEA buys. What it involves and why newcomer banking matters to big lenders.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 178.83 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 184.61 (-3.1%), 50d 193.66 (-7.7%), 200d 193.04 (-7.4%); 50d above 200d
Momentum: RSI(14) 33.7 | MACD -4.624 vs signal -4.295 (histogram -0.330)
Returns: 1d +0.0% | 5d +0.4% | 1m -4.7% | 3m -12.3%
52-week range: 157.85 - 217.87 (now 35.0% of the way up)
Volatility: ATR(14) 3.36 (1.9% of price) | annualised 20d 20.7%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 246.05B
Valuation: trailing P/E 15.63 | forward P/E 12.84 | P/B 2.60 | PEG n/a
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
Price target: mean 200.88 (+12.3% vs last close), range 180.44 - 221.04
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

- [Teva Pharmaceutical Industries stock: FDA withdraws Teva ANDA approvals](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a7681cc495393959cc0cbc4bd3e&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2fteva-pharmaceutical-industries-stock-fda-withdraws-teva-anda-approvals%2f70692460&c=5759261760881613202&mkt=en-us)  
  <sub>Ad Hoc News, 12h ago</sub>  
  Teva Pharmaceutical Industries stock faces an FDA withdrawal covering several applications held by indirect subsidiaries. The action takes effect on January 20, 2027. The FDA withdrew approval of 23 ...
- [以色列股市ETF前十大重仓股占比53.5431%，第一大重仓股为Teva Pharmaceutical Industries Limited ORD](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a7681cc495393959cc0cbc4bd3e&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fetfzcg%2f2026-12-21%2fdoc-inkevtpe8715474.shtml&c=2416631191397553140&mkt=en-us)  
  <sub>新浪财经, 16h ago</sub>  
  其中，第一大重仓股为Teva Pharmaceutical Industries Limited ORD，持仓占比11.9203%；第二大重仓股为Bank Leumi Le Israel BM ORD，占比8.4025%；第三大重仓股为Bank Hapoalim B.M. ORD，占比7.4671%。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.74 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 39.31 (+1.1%), 50d 40.58 (-2.1%), 200d 35.81 (+11.0%); 50d above 200d
Momentum: RSI(14) 50.4 | MACD -0.406 vs signal -0.544 (histogram 0.138)
Returns: 1d -0.2% | 5d +3.0% | 1m +3.1% | 3m +0.5%
52-week range: 28.35 - 44.50 (now 70.5% of the way up)
Volatility: ATR(14) 1.21 (3.0% of price) | annualised 20d 27.5%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 46.36B
Valuation: trailing P/E 90.31 | forward P/E 12.73 | P/B 5.81 | PEG n/a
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
Price target: mean 50.54 (+27.2% vs last close), range 42.12 - 57.00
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

- [Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a79152f48ba891055481254bb18&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2ftm-stock&c=6334363446814354662&mkt=en-us)  
  <sub>Insider, 15h ago</sub>  
  Live Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares) stock price, chart, historical prices and key figures from Markets Insider.
- [Zedcor Inc. Announces Three-Year Enterprise Agreement with Major U.S. Grocery Retailer for a Minimum of 600 MobileyeZ(TM) Security Towers and 50 ZBox Units](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a79152f48ba891055481254bb18&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fzedcor-inc-announces-three-year-enterprise-agreement-with-major-u-s-grocery-retailer-for-a-minimum-ce7850d3d988ff23&c=7579264577505416781&mkt=en-us)  
  <sub>MarketScreener, 12h ago</sub>  
  Zedcor Inc. is a technology-enabled company. It operates throughout Canada with equipment and service centers in British Columbia, Alberta, Manitoba, and Ontario. It also operates in the United States ...
- [Toyota readies for Dakar 2027 with an all-new Hilux and hydrogen power](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a79152f48ba891055481254bb18&url=https%3a%2f%2fwww.timeslive.co.za%2fmotoring%2f2026-12-21-toyota-readies-for-dakar-2027-with-an-all-new-hilux-and-hydrogen-power%2f&c=5329708971599724725&mkt=en-us)  
  <sub>TimesLIVE, 15h ago</sub>  
  Like Toyota’s other Ultimate class challengers, it draws on the ninth generation of the legendary Hilux, and power comes from a twin-turbo V6 based on the 3.5-litre V35A petrol engine that also powers ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 214.38 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 210.92 (+1.6%), 50d 205.51 (+4.3%), 200d 194.52 (+10.2%); 50d above 200d
Momentum: RSI(14) 57.2 | MACD 0.196 vs signal 0.959 (histogram -0.763)
Returns: 1d +3.9% | 5d +2.1% | 1m +1.6% | 3m +11.6%
52-week range: 166.50 - 248.29 (now 58.5% of the way up)
Volatility: ATR(14) 4.35 (2.0% of price) | annualised 20d 28.5%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 251.52B
Valuation: trailing P/E 9.59 | forward P/E 13.59 | P/B 17.06 | PEG n/a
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
Price target: mean 238.08 (+11.1% vs last close), range 230.00 - 253.00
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 154.64 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 157.47 (-1.8%), 50d 166.93 (-7.4%), 200d 157.55 (-1.8%); 50d above 200d
Momentum: RSI(14) 42.5 | MACD -3.942 vs signal -3.657 (histogram -0.286)
Returns: 1d +0.2% | 5d +2.3% | 1m -2.7% | 3m -2.6%
52-week range: 116.69 - 187.25 (now 53.8% of the way up)
Volatility: ATR(14) 3.50 (2.3% of price) | annualised 20d 28.4%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 630.81B
Valuation: trailing P/E 15.48 | forward P/E 12.69 | P/B 2.37 | PEG n/a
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
Price target: mean 183.57 (+18.7% vs last close), range 162.00 - 213.00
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

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 5 headline(s), none naming XOM)

## Whole-market funds

### Farm goods basket (DBA) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [포인트모바일 수주공시 - 아마존 미국 PM84P 터미널 공급 182.9억원 (매출액대비 20.97 %)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293aa13b9f495d9a2bb6ca3d5e0958&url=https%3a%2f%2fwww.hankyung.com%2farticle%2f202612212463L&c=6640969211307308669&mkt=en-us)  
  <sub>한국경제, 12h ago</sub>  
  포인트모바일(318020)은 아마존 미국 PM84P 터미널 공급에 관한 단일판매ㆍ공급계약체결 을 21일에 공시했다. 계약 상대방은 3MD Inc.(DBA Denali Advanced Integration)이고, 계약금액은 182.9억원 규모로 최근 포인트모바일 매출액 872억원 대비 약 20.97 % 수준이다. 이번 계약의 기간은 2026년 12월 18일 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.73 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 26.29 (-2.1%), 50d 26.77 (-3.9%), 200d 27.44 (-6.2%); 50d below 200d
Momentum: RSI(14) 35.7 | MACD -0.219 vs signal -0.208 (histogram -0.011)
Returns: 1d -1.9% | 5d -1.3% | 1m -1.8% | 3m -9.9%
52-week range: 25.44 - 29.49 (now 7.2% of the way up)
Volatility: ATR(14) 0.25 (1.0% of price) | annualised 20d 12.4%
Volume: 0.34x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 27.60M | fund size: 710.15M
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.41 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 29.26 (-2.9%), 50d 31.03 (-8.5%), 200d 30.18 (-5.9%); 50d above 200d
Momentum: RSI(14) 34.4 | MACD -0.578 vs signal -0.612 (histogram 0.034)
Returns: 1d -2.6% | 5d -0.3% | 1m -4.1% | 3m -12.4%
52-week range: 22.36 - 34.10 (now 51.5% of the way up)
Volatility: ATR(14) 0.43 (1.5% of price) | annualised 20d 19.1%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 111.40M | fund size: 3.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 7 headline(s), none naming DBC)

### Developing country bonds (EMB) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Top Emerging-Market Trades for 2027: From Pimco to BlackRock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a9aa0a74e07a97284a08d12d41c&url=https%3a%2f%2fwww.ainvest.com%2fnews%2ftop-emerging-market-trades-for-2027-from-pimco-to-blackrock-2612%2f&c=14568737730751686476&mkt=en-us)  
  <sub>ainvest, 32h ago</sub>  
  Pimco and BlackRock are constructive on emerging-market debt but split on timing for local-currency and duration risk.
- [伯特利5项专利诉讼一审落槌 法院确认相关专利权、申请权归公司](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a9aa0a74e07a97284a08d12d41c&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fauto%2f2026-12-21%2fdoc-inkewuyp7675733.shtml&c=11265941737692999637&mkt=en-us)  
  <sub>新浪财经, 18h ago</sub>  
  公告指出，伯特利认为苏州坐标系智能科技有限公司取得的5项专利属于非法取得，颜士富（被告三）、杨昆（被告四）通过所获知的伯特利电子机械制动系统（EMB）等产品相关核心技术秘密。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.69 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 90.18 (-0.5%), 50d 90.97 (-1.4%), 200d 93.88 (-4.5%); 50d below 200d
Momentum: RSI(14) 38.0 | MACD -0.336 vs signal -0.346 (histogram 0.010)
Returns: 1d -0.0% | 5d -0.5% | 1m -0.7% | 3m -4.3%
52-week range: 89.69 - 97.74 (now 0.0% of the way up)
Volatility: ATR(14) 0.37 (0.4% of price) | annualised 20d 6.2%
Volume: 0.05x the 20-day average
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
Share count change: 1 week: +0.2% (28.24M) over 7d | 1 month: -0.3% (-38.69M) over 30d | 3 months: -6.8% (-983.99M) over 91d
Shares outstanding: 149.29M | fund size: 13.39B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ High Yield Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a98194e40cab448a6f0d8149450&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-high-yield-corporate-bond-etf-us4642885135&c=11187015671166576047&mkt=en-us)  
  <sub>Insider, 8h ago</sub>  
  Live iShares iBoxx $ High Yield Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.00 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 76.26 (-0.3%), 50d 76.75 (-1.0%), 200d 78.79 (-3.5%); 50d below 200d
Momentum: RSI(14) 38.5 | MACD -0.219 vs signal -0.235 (histogram 0.016)
Returns: 1d -0.0% | 5d -0.1% | 1m -0.7% | 3m -3.4%
52-week range: 75.95 - 81.18 (now 1.1% of the way up)
Volatility: ATR(14) 0.25 (0.3% of price) | annualised 20d 3.5%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 195.60M | fund size: 14.87B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Bond Traders Look Past Holidays, Anticipate January Testing](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a912ade4502bfbc1cb560944d73&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fbond-traders-look-past-holidays-anticipate-january-testing-2612%2f&c=12732728425454821487&mkt=en-us)  
  <sub>ainvest, 25h ago</sub>  
  Treasury trading is set to thin over the holidays before January tests the long end, with the 10-year yield at 4.98% and the 2s10s curve at 17 basis points.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.71 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 91.30 (-0.6%), 50d 91.01 (-0.3%), 200d 92.94 (-2.4%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD 0.069 vs signal 0.126 (histogram -0.057)
Returns: 1d -0.3% | 5d -1.4% | 1m -0.1% | 3m -0.5%
52-week range: 88.92 - 97.99 (now 19.7% of the way up)
Volatility: ATR(14) 0.46 (0.5% of price) | annualised 20d 6.7%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 146.00M | fund size: 13.24B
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 267.86 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 268.58 (-0.3%), 50d 272.87 (-1.8%), 200d 280.18 (-4.4%); 50d below 200d
Momentum: RSI(14) 48.5 | MACD -2.827 vs signal -2.808 (histogram -0.019)
Returns: 1d +0.4% | 5d +2.7% | 1m +1.4% | 3m -6.7%
52-week range: 239.61 - 305.09 (now 43.1% of the way up)
Volatility: ATR(14) 4.82 (1.8% of price) | annualised 20d 23.0%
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
Weighted price target: +12.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 281.05M | fund size: 75.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 7 headline(s), none naming IWM)

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ Investment Grade Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a97add94ed99449581219e6c79b&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-investment-grade-corporate-bond-etf-us4642872422&c=7135113393734162226&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live iShares iBoxx $ Investment Grade Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 102.98 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 103.55 (-0.5%), 50d 103.58 (-0.6%), 200d 106.40 (-3.2%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -0.053 vs signal -0.016 (histogram -0.036)
Returns: 1d -0.2% | 5d -1.0% | 1m -0.1% | 3m -2.0%
52-week range: 101.83 - 111.72 (now 11.6% of the way up)
Volatility: ATR(14) 0.47 (0.5% of price) | annualised 20d 5.3%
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 293.50M | fund size: 30.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The chief strategist at a $64 billion firm shares 4 trades to defend against looming rate hikes](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a7e5c674f87860d34f443a17b30&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fthe-chief-strategist-at-a-64-billion-firm-shares-4-trades-to-defend-against-looming-rate-hikes%2far-AA2k2DGb&c=9618135043384960825&mkt=en-us)  
  <sub>Markets Insider on MSN, 12h ago</sub>  
  Sanctuary Wealth warns the S&P 500 could fall to its March 2026 lows, implying downside of more than 11%.
- [Stocks' Extra Pay for Risk Is Thin. The Bond Market Did Most of the Shrinking.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a7e5c674f87860d34f443a17b30&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fstocks-extra-pay-for-risk-is-thin-the-bond-market-did-most-of-the-shrinking-2612%2f&c=5183478907149770136&mkt=en-us)  
  <sub>ainvest, 32h ago</sub>  
  The S&P 500's equity risk premium is thin, with LENSE's earnings-yield gap at −0.7 points on Dec. 18 against a 4.98% 10-year Treasury yield.
- [S&P 500 Rallies As AI Tech Stocks Rebound](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a7e5c674f87860d34f443a17b30&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979381-sp500-rallies-ai-tech-stocks-rebound&c=2422827263097975070&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  The S&P 500 roared back in the latter part of the trading week ending on Friday, 18 December 2026. The index closed out the week at 7,301.33.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 214.60 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 215.17 (-0.3%), 50d 216.27 (-0.8%), 200d 210.47 (+2.0%); 50d above 200d
Momentum: RSI(14) 49.4 | MACD -1.178 vs signal -0.977 (histogram -0.201)
Returns: 1d -0.2% | 5d +2.1% | 1m +1.4% | 3m +0.8%
52-week range: 188.07 - 223.33 (now 75.2% of the way up)
Volatility: ATR(14) 3.11 (1.4% of price) | annualised 20d 18.2%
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
Weighted price target: -4.9% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 155.55M | fund size: 33.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Bond Traders Look Past Holidays, Anticipate January Testing](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a8f2c6c4305a724f7c9d90117b2&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fbond-traders-look-past-holidays-anticipate-january-testing-2612%2f&c=12732728425454821487&mkt=en-us)  
  <sub>ainvest, 25h ago</sub>  
  Treasury trading is set to thin over the holidays before January tests the long end, with the 10-year yield at 4.98% and the 2s10s curve at 17 basis points.
- [Federal Reserve: Rate hikes expected in January and March - TD Securities](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a8f2c6c4305a724f7c9d90117b2&url=https%3a%2f%2fwww.fxstreet.com%2fnews%2ffederal-reserve-rate-hikes-expected-in-january-and-march-td-securities-202612211332&c=9650938134627748252&mkt=en-us)  
  <sub>FXStreet, 9h ago</sub>  
  TD Securities economists Oscar Muñoz and Eli Nir expect the Federal Reserve (Fed) to raise interest rates in January and March 2027, with risks of further tightening if inflation fails to make clear ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.08 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 81.35 (-0.3%), 50d 81.38 (-0.4%), 200d 81.85 (-0.9%); 50d below 200d
Momentum: RSI(14) 37.4 | MACD -0.037 vs signal -0.017 (histogram -0.020)
Returns: 1d -0.0% | 5d -0.5% | 1m -0.4% | 3m -0.3%
52-week range: 81.05 - 83.18 (now 1.2% of the way up)
Volatility: ATR(14) 0.13 (0.2% of price) | annualised 20d 2.4%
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
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 31.5% of open interest (3,991,698 contracts)
Change on the week: -2.1% of open interest
Crowding: 70% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 209.30M | fund size: 16.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBonds Oct 2033 term TIPS ETF declares quarterly distribution of $0.4088](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a95f5c74066b13bcb90be3bebfc&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fishares-ibonds-oct-2033-term-tips-etf-declares-quarterly-distribution-of-0-4088%2far-AA2jZC3V&c=9604725697249108086&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 32h ago</sub>  
  Day SEC Yield of 7.12% as of Dec. 17. Payable Dec 23; for shareholders of record Dec 18; ex-div Dec 18. More on iShares iBonds Oct 2033 Term TIPS ETF Seeking Alpha’s Quant Rating on iShares iBonds Oct ...
- [Western Asset Inflation-Linked Opportunities & Income Fund Q3 2026 Commentary](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a95f5c74066b13bcb90be3bebfc&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979303-western-asset-inflation-linked-opportunities-and-income-fund-q3-2026-commentary&c=13235669435022940527&mkt=en-us)  
  <sub>Seeking Alpha, 27h ago</sub>  
  Yield-curve positioning was a contributor, mostly benefiting from the underweight of the 5-year part of the curve, which underperformed.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.08 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 104.80 (-0.7%), 50d 105.27 (-1.1%), 200d 107.85 (-3.5%); 50d below 200d
Momentum: RSI(14) 37.4 | MACD -0.223 vs signal -0.194 (histogram -0.028)
Returns: 1d -0.1% | 5d -1.0% | 1m -0.9% | 3m -1.4%
52-week range: 103.90 - 111.88 (now 2.2% of the way up)
Volatility: ATR(14) 0.36 (0.4% of price) | annualised 20d 5.7%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 177.70M | fund size: 18.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [TLT sees surging ETF inflows as US debt nears $41 trillion and 30-year yields slide](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a93aae4443983aaf5121733a204&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2ftlt-sees-surging-etf-inflows-as-us-debt-nears-41-trillion-and-30-year-yields-slide%2far-AA2jZSqZ&c=17227895100967493671&mkt=en-us)  
  <sub>Benzinga on MSN, 30h ago</sub>  
  The iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT) has stabilized in the fourth quarter as investors have continued to buy the dip. After falling to $76.43 in October, it has rebounded to $80.34.
- [Bond Traders Look Past Holidays, Anticipate January Testing](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a93aae4443983aaf5121733a204&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fbond-traders-look-past-holidays-anticipate-january-testing-2612%2f&c=12732728425454821487&mkt=en-us)  
  <sub>ainvest, 25h ago</sub>  
  Treasury trading is set to thin over the holidays before January tests the long end, with the 10-year yield at 4.98% and the 2s10s curve at 17 basis points.
- [Stocks' Extra Pay for Risk Is Thin. The Bond Market Did Most of the Shrinking.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a93aae4443983aaf5121733a204&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fstocks-extra-pay-for-risk-is-thin-the-bond-market-did-most-of-the-shrinking-2612%2f&c=5183478907149770136&mkt=en-us)  
  <sub>ainvest, 32h ago</sub>  
  The S&P 500's equity risk premium is thin, with LENSE's earnings-yield gap at −0.7 points on Dec. 18 against a 4.98% 10-year Treasury yield.
- [Treasury options see record surge as traders position for yield drop](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a93aae4443983aaf5121733a204&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4684938-treasury-options-see-record-surge-as-traders-position-for-yield-drop&c=10014977034760887118&mkt=en-us)  
  <sub>Seeking Alpha, 13h ago</sub>  
  Treasury options open interest rose a record 1.03 million contracts; Global Markets Investor says bets align with 10-year yields below 4% by Jan.
- [미국 국가부채 41조 달러 육박···장기 국채 ETF(TLT)에 자금 유입 급증](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a93aae4443983aaf5121733a204&url=https%3a%2f%2fkr.benzinga.com%2fnews%2fusa%2ftrading%2f%25eb%25af%25b8%25ea%25b5%25ad-%25ea%25b5%25ad%25ea%25b0%2580%25eb%25b6%2580%25ec%25b1%2584-41%25ec%25a1%25b0-%25eb%258b%25ac%25eb%259f%25ac-%25ec%259c%25a1%25eb%25b0%2595%25ec%259e%25a5%25ea%25b8%25b0-%25ea%25b5%25ad%25ec%25b1%2584-etftlt%25ec%2597%2590-%25ec%259e%2590%25ea%25b8%2588%2f&c=9546444774805288469&mkt=en-us)  
  <sub>kr.benzinga, 17h ago</sub>  
  iShares 20년 이상 만기 국채 ETF(NASDAQ:TLT)는 투자자들이 하락세에서 매수를 이어가면서 4분기에 안정세를 보인다. 10월에 76.43달러까지 하락한 후 80.34달러로 반등했다. 하지만 여전히 2020년에 기록한 사상 최고가인 179.55달러보다는 훨씬 낮은 수준이다.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 79.93 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 81.04 (-1.4%), 50d 80.78 (-1.1%), 200d 83.30 (-4.1%); 50d below 200d
Momentum: RSI(14) 42.0 | MACD 0.028 vs signal 0.141 (histogram -0.113)
Returns: 1d -0.5% | 5d -2.9% | 1m -0.5% | 3m -2.2%
52-week range: 77.11 - 90.82 (now 20.5% of the way up)
Volatility: ATR(14) 0.75 (0.9% of price) | annualised 20d 12.3%
Volume: 0.11x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 109.70M | fund size: 8.77B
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.67 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 30.01 (-1.2%), 50d 29.49 (+0.6%), 200d 28.39 (+4.5%); 50d above 200d
Momentum: RSI(14) 44.7 | MACD 0.215 vs signal 0.248 (histogram -0.033)
Returns: 1d -2.7% | 5d -2.1% | 1m +0.1% | 3m +4.2%
52-week range: 26.47 - 30.50 (now 79.3% of the way up)
Volatility: ATR(14) 0.20 (0.7% of price) | annualised 20d 12.2%
Volume: 0.09x the 20-day average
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
Share count change: 1 week: -0.4% (-2.04M) over 7d | 1 month: -1.8% (-8.63M) over 30d | 3 months: +52.2% (162.97M) over 91d
Shares outstanding: 16.02M | fund size: 475.10M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming UUP)

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 83.16 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 84.83 (-2.0%), 50d 86.34 (-3.7%), 200d 87.54 (-5.0%); 50d below 200d
Momentum: RSI(14) 40.0 | MACD -1.061 vs signal -0.836 (histogram -0.225)
Returns: 1d +0.7% | 5d -0.3% | 1m -1.7% | 3m -7.0%
52-week range: 79.18 - 93.19 (now 28.4% of the way up)
Volatility: ATR(14) 1.08 (1.3% of price) | annualised 20d 17.8%
Volume: 0.07x the 20-day average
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
Weighted price target: +23.6% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 282.09M | fund size: 23.46B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming VGK)

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard FTSE Emerging Markets ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293a8b7ad84ea68a49f420e6649d61&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvanguard-ftse-emerging-markets-index-fund-etf-shares-us9220428588&c=16767634429554103983&mkt=en-us)  
  <sub>Insider, 12h ago</sub>  
  Live Vanguard FTSE Emerging Markets ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.69 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 53.58 (-1.6%), 50d 55.27 (-4.7%), 200d 57.83 (-8.9%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -0.717 vs signal -0.748 (histogram 0.031)
Returns: 1d +0.1% | 5d +0.5% | 1m +0.1% | 3m -13.8%
52-week range: 50.62 - 61.44 (now 19.2% of the way up)
Volatility: ATR(14) 0.98 (1.9% of price) | annualised 20d 31.2%
Volume: 0.05x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.31 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +58.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 1.42B | fund size: 74.73B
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 72.92 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 69.48 (+5.0%), 50d 75.34 (-3.2%), 200d 88.00 (-17.1%); 50d below 200d
Momentum: RSI(14) 56.1 | MACD -0.835 vs signal -1.765 (histogram 0.930)
Returns: 1d +1.2% | 5d +6.0% | 1m +9.6% | 3m -21.5%
52-week range: 64.56 - 102.94 (now 21.8% of the way up)
Volatility: ATR(14) 1.86 (2.5% of price) | annualised 20d 26.2%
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
Weighted price target: +56.9% above the current prices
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
Share count change: 1 week: -4.4% (-24.73M) over 7d | 1 month: -16.2% (-103.40M) over 30d | 3 months: -16.0% (-101.85M) over 91d
Shares outstanding: 7.33M | fund size: 534.29M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming ARGT)

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 112.71 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 110.63 (+1.9%), 50d 113.37 (-0.6%), 200d 121.36 (-7.1%); 50d below 200d
Momentum: RSI(14) 52.0 | MACD 0.003 vs signal -0.485 (histogram 0.488)
Returns: 1d -0.6% | 5d +1.0% | 1m +8.6% | 3m -11.1%
52-week range: 101.51 - 137.69 (now 31.0% of the way up)
Volatility: ATR(14) 2.37 (2.1% of price) | annualised 20d 33.4%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 2.55M | fund size: 287.42M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 9 headline(s), none naming EIS)

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EPOL: Concentration In Financials Looks Like A Strength](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b236b2348e7b21b37815bf01fba&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979302-epol-concentration-in-financials-looks-like-a-strength&c=8705057586658787559&mkt=en-us)  
  <sub>Seeking Alpha, 27h ago</sub>  
  In addition to the sector concentration risk that I mentioned earlier, there is also concentration risk for the individual equity holdings in the fund. The top three holdings account for about 32.5% ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.56 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 40.47 (-2.2%), 50d 42.36 (-6.6%), 200d 41.10 (-3.7%); 50d above 200d
Momentum: RSI(14) 41.8 | MACD -0.996 vs signal -0.916 (histogram -0.079)
Returns: 1d +1.1% | 5d +0.2% | 1m -5.6% | 3m -13.2%
52-week range: 34.48 - 45.76 (now 45.0% of the way up)
Volatility: ATR(14) 0.80 (2.0% of price) | annualised 20d 32.7%
Volume: 0.07x the 20-day average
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
Weighted price target: +13.9% above the current prices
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
Share count change: 1 week: +1.4% (18.00M) over 7d | 1 month: +37.0% (347.45M) over 30d | 3 months: +69.2% (526.67M) over 91d
Shares outstanding: 32.55M | fund size: 1.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.39 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 27.47 (-3.9%), 50d 28.35 (-6.9%), 200d 28.81 (-8.4%); 50d below 200d
Momentum: RSI(14) 36.2 | MACD -0.633 vs signal -0.462 (histogram -0.171)
Returns: 1d +0.8% | 5d -1.4% | 1m -2.9% | 3m -9.3%
52-week range: 25.60 - 30.43 (now 16.4% of the way up)
Volatility: ATR(14) 0.43 (1.6% of price) | annualised 20d 23.6%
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
Weighted price target: -4.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 63.60M | fund size: 1.68B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWA)

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Canada ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293afe19044833976c05bbfd42f7d9&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-canada-etf-us4642865095&c=5831857821723746335&mkt=en-us)  
  <sub>Business Insider, 15h ago</sub>  
  Latest quote: 56.75 +0.21 (+0.38%) No data available Try again later Snapshot Updated Dec 21, 2026 03:11:01 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.46 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 57.28 (-1.4%), 50d 58.92 (-4.2%), 200d 58.67 (-3.8%); 50d above 200d
Momentum: RSI(14) 41.7 | MACD -0.733 vs signal -0.653 (histogram -0.080)
Returns: 1d -0.1% | 5d +0.3% | 1m +0.4% | 3m -7.1%
52-week range: 53.21 - 62.64 (now 34.5% of the way up)
Volatility: ATR(14) 0.83 (1.5% of price) | annualised 20d 18.7%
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
Weighted price target: +11.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 94.80M | fund size: 5.35B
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 49.61 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 50.34 (-1.5%), 50d 51.08 (-2.9%), 200d 51.19 (-3.1%); 50d below 200d
Momentum: RSI(14) 44.4 | MACD -0.652 vs signal -0.476 (histogram -0.176)
Returns: 1d +1.1% | 5d +0.7% | 1m -0.7% | 3m -4.9%
52-week range: 46.79 - 54.72 (now 35.6% of the way up)
Volatility: ATR(14) 0.76 (1.5% of price) | annualised 20d 21.9%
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
Weighted price target: +8.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 7.65M | fund size: 379.52M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWD)

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWG: Pretty Resilient Overall To Gas And Macro, But Data-Centres Are A Swing Factor](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293aeaba8c401e9ca525dec275b135&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979290-ewg-pretty-resilient-overall-to-gas-and-macro-but-data-centres-are-a-swing-factor&c=14372259003245194195&mkt=en-us)  
  <sub>Seeking Alpha, 29h ago</sub>  
  The EWG ETF is resilient to high gas and macro pressure, with defense and insurers supporting it while data-centre exposure and autos add risk.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.81 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 39.99 (-0.5%), 50d 41.05 (-3.0%), 200d 41.79 (-4.8%); 50d below 200d
Momentum: RSI(14) 45.2 | MACD -0.546 vs signal -0.524 (histogram -0.022)
Returns: 1d +1.1% | 5d +1.6% | 1m -1.0% | 3m -6.7%
52-week range: 38.08 - 44.59 (now 26.5% of the way up)
Volatility: ATR(14) 0.56 (1.4% of price) | annualised 20d 18.3%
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
Weighted price target: +19.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 79.50M | fund size: 3.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Italy ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293af4f1e44428abd0dea70d914ce1&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-italy-etf-us46434g8309&c=4736978543596898880&mkt=en-us)  
  <sub>Business Insider, 14h ago</sub>  
  Latest quote: 54.63 +1.07 (+2.00%) No data available Try again later Snapshot Updated Dec 21, 2026 04:01:01 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.33 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 54.90 (-1.0%), 50d 55.92 (-2.8%), 200d 58.15 (-6.6%); 50d below 200d
Momentum: RSI(14) 45.2 | MACD -0.782 vs signal -0.670 (histogram -0.112)
Returns: 1d +1.4% | 5d +0.2% | 1m -1.9% | 3m -10.6%
52-week range: 50.70 - 63.35 (now 28.7% of the way up)
Volatility: ATR(14) 0.88 (1.6% of price) | annualised 20d 23.0%
Volume: 0.02x the 20-day average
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
Weighted price target: +19.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 8.55M | fund size: 464.56M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Japan's 31-Year Rate High Is Still Below Inflation](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ae0c2774024ba067af3b774ec03&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fjapans-31-year-rate-high-is-still-below-inflation-2612%2f&c=10559580541525401034&mkt=en-us)  
  <sub>ainvest, 25h ago</sub>  
  The Bank of Japan raised its overnight call rate to 1.5% on Dec. 18, a 31-year high, with the yen near 161.30 per dollar.
- [iShares MSCI Japan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ae0c2774024ba067af3b774ec03&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-japan-etf-us46434g8226&c=13681968954991906737&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live iShares MSCI Japan ETF price, chart, historical prices and fund holdings from Markets Insider.
- [After the BOJ, EWJV Is a Bank Trade, Not a Yen Trade](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ae0c2774024ba067af3b774ec03&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fafter-the-boj-ewjv-is-a-bank-trade-not-a-yen-trade-2612%2f&c=13418975290388360016&mkt=en-us)  
  <sub>ainvest, 31h ago</sub>  
  Shares MSCI Japan Value ETF (EWJV) is a bank-earnings trade after the BOJ's rate hike, not a yen-recovery bet.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.10 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 88.55 (+0.6%), 50d 90.98 (-2.1%), 200d 91.90 (-3.0%); 50d below 200d
Momentum: RSI(14) 50.2 | MACD -0.864 vs signal -1.033 (histogram 0.169)
Returns: 1d +0.5% | 5d +3.2% | 1m +2.4% | 3m -9.8%
52-week range: 80.46 - 99.32 (now 45.8% of the way up)
Volatility: ATR(14) 1.55 (1.7% of price) | annualised 20d 26.6%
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
Weighted price target: +19.4% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 227.85M | fund size: 20.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Switzerland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293aee8fe249dfabcc596019b77f4f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-switzerland-etf-us4642867497&c=8741580649413279556&mkt=en-us)  
  <sub>Business Insider, 10h ago</sub>  
  Latest quote: 61.02 0.00 (0.00%) No data available Try again later Snapshot Updated Dec 21, 2026 08:31:01 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.33 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 62.56 (-2.0%), 50d 63.13 (-2.8%), 200d 61.91 (-0.9%); 50d above 200d
Momentum: RSI(14) 41.2 | MACD -0.710 vs signal -0.492 (histogram -0.218)
Returns: 1d +0.5% | 5d +0.4% | 1m -1.8% | 3m +0.2%
52-week range: 56.31 - 66.56 (now 49.0% of the way up)
Volatility: ATR(14) 0.71 (1.2% of price) | annualised 20d 16.6%
Volume: 0.03x the 20-day average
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
Weighted price target: +4.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 28.62M | fund size: 1.76B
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.40 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 60.61 (+1.3%), 50d 62.83 (-2.3%), 200d 65.02 (-5.6%); 50d below 200d
Momentum: RSI(14) 50.4 | MACD -0.685 vs signal -0.926 (histogram 0.241)
Returns: 1d +0.3% | 5d +3.6% | 1m +1.0% | 3m -10.5%
52-week range: 55.33 - 71.61 (now 37.3% of the way up)
Volatility: ATR(14) 0.98 (1.6% of price) | annualised 20d 24.7%
Volume: 0.02x the 20-day average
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
Weighted price target: +43.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 5.55M | fund size: 340.77M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWN)

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.56 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 56.10 (-2.8%), 50d 57.27 (-4.7%), 200d 58.16 (-6.2%); 50d below 200d
Momentum: RSI(14) 38.6 | MACD -1.010 vs signal -0.783 (histogram -0.227)
Returns: 1d +1.0% | 5d -0.9% | 1m -3.3% | 3m -11.4%
52-week range: 51.63 - 63.23 (now 25.3% of the way up)
Volatility: ATR(14) 0.86 (1.6% of price) | annualised 20d 20.4%
Volume: 0.07x the 20-day average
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
Weighted price target: +14.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 37.35M | fund size: 2.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 4 headline(s), none naming EWP)

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 78.41 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 84.56 (-7.3%), 50d 93.80 (-16.4%), 200d 96.25 (-18.5%); 50d below 200d
Momentum: RSI(14) 41.6 | MACD -4.535 vs signal -4.267 (histogram -0.268)
Returns: 1d -0.2% | 5d -2.7% | 1m -6.6% | 3m -31.9%
52-week range: 61.64 - 118.00 (now 29.8% of the way up)
Volatility: ATR(14) 4.34 (5.5% of price) | annualised 20d 98.1%
Volume: 0.07x the 20-day average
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
Weighted price target: +58.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 85.00M | fund size: 6.66B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming EWT)

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 44.97 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 46.32 (-2.9%), 50d 46.97 (-4.3%), 200d 46.96 (-4.2%); 50d above 200d
Momentum: RSI(14) 38.4 | MACD -0.584 vs signal -0.352 (histogram -0.232)
Returns: 1d +0.2% | 5d -2.1% | 1m -1.1% | 3m -5.7%
52-week range: 43.54 - 49.39 (now 24.4% of the way up)
Volatility: ATR(14) 0.61 (1.4% of price) | annualised 20d 19.5%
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
Weighted price target: +20.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 67.80M | fund size: 3.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming EWU)

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 69.26 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 71.32 (-2.9%), 50d 73.67 (-6.0%), 200d 75.32 (-8.0%); 50d below 200d
Momentum: RSI(14) 39.0 | MACD -1.598 vs signal -1.329 (histogram -0.269)
Returns: 1d +0.6% | 5d -0.5% | 1m -4.5% | 3m -7.0%
52-week range: 67.05 - 81.23 (now 15.6% of the way up)
Volatility: ATR(14) 1.40 (2.0% of price) | annualised 20d 22.7%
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
Weighted price target: +16.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 18.90M | fund size: 1.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming EWW)

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [BlackRock's Korea-focused ETF selling adds to won volatility](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b0b18a24eb58fcdd6be7c7c5ed5&url=https%3a%2f%2fwww.koreaherald.com%2farticle%2f10976149&c=14030429001403086650&mkt=en-us)  
  <sub>The Korea Herald, 22h ago</sub>  
  BlackRock's sales of South Korean shares to fund year-end distributions of about $2.35 billion from its Korea-focused exchange-traded fund have increased pressu ...
- [Share buybacks prop up KOSPI as foreigners sell](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b0b18a24eb58fcdd6be7c7c5ed5&url=https%3a%2f%2fwww.msn.com%2fen-xl%2fmoney%2feconomy%2fshare-buybacks-prop-up-kospi-as-foreigners-sell%2far-AA2jXhbp&c=12310796038079453312&mkt=en-us)  
  <sub>The Chosun Ilbo on MSN, 18h ago</sub>  
  The money that propped up this year's KOSPI was the money companies spent buying back their own shares. While foreigners sold 230 trillion Korean won, companies absorbed 89 trillion Korean won.
- [South Korea's KOSPI Settles Above 5,200 as AI Chip Rally Reignites; KOSDAQ Jumps 2.5%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b0b18a24eb58fcdd6be7c7c5ed5&url=https%3a%2f%2ffinance.biggo.com%2fnews%2f5f2a505b-889b-455d-b97d-6989d3edf778&c=12164974492879308403&mkt=en-us)  
  <sub>finance.biggo, 22h ago</sub>  
  South Korea's KOSPI climbed more than 1% in early trading on the 21st to reclaim the 5,200 level at 5,203.00, while the KOSDAQ rose 2.5% to ...
- [iShares MSCI South Korea ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b0b18a24eb58fcdd6be7c7c5ed5&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fewy&c=790452059397338268&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live iShares MSCI South Korea ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 126.56 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 138.34 (-8.5%), 50d 144.79 (-12.6%), 200d 164.58 (-23.1%); 50d below 200d
Momentum: RSI(14) 41.0 | MACD -5.265 vs signal -3.746 (histogram -1.519)
Returns: 1d +0.9% | 5d -9.3% | 1m -6.0% | 3m -34.3%
52-week range: 91.34 - 219.20 (now 27.5% of the way up)
Volatility: ATR(14) 6.75 (5.3% of price) | annualised 20d 84.2%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 75.60M | fund size: 9.57B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Brazil ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b12b0f14c528b6c8e915246d06b&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-brazil-etf-us4642864007&c=13141490501046829478&mkt=en-us)  
  <sub>Business Insider, 12h ago</sub>  
  Latest quote: 29.75 +0.07 (+0.24%) No data available Try again later Snapshot Updated Dec 21, 2026 09:05:01 AM ET Historical Prices No data available Try again later ...
- [Mercado entra na reta final de 2026 com Focus e decisões políticas no radar; Ibovespa em dólar sobe hoje (21)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b12b0f14c528b6c8e915246d06b&url=https%3a%2f%2fwww.moneytimes.com.br%2fmercado-entra-na-reta-final-de-2026-com-focus-e-decisoes-politicas-no-radar-ibovespa-em-dolar-sobe-hoje-21-igdl%2f&c=17762045249169720937&mkt=en-us)  
  <sub>Money Times, 15h ago</sub>  
  Em semana mais curta devido ao feriado de Natal, que deixará a bolsa de valores (B3) sem negociações nos dias 24 e 25, o mercado segue direcionando o ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.74 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 30.60 (-2.8%), 50d 33.50 (-11.2%), 200d 36.07 (-17.6%); 50d below 200d
Momentum: RSI(14) 40.9 | MACD -0.953 vs signal -1.008 (histogram 0.055)
Returns: 1d +0.2% | 5d -0.3% | 1m +0.8% | 3m -22.3%
52-week range: 28.54 - 43.54 (now 8.0% of the way up)
Volatility: ATR(14) 0.83 (2.8% of price) | annualised 20d 46.3%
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
Weighted price target: +34.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 200.55M | fund size: 5.96B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI South Africa ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b2050c341858be13405d186e374&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-south-africa-etf-us4642867802&c=6489756991578953506&mkt=en-us)  
  <sub>Business Insider, 11h ago</sub>  
  Latest quote: 60.64 +1.19 (+2.00%) No data available Try again later Snapshot Updated Dec 21, 2026 06:37:01 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.07 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 60.20 (-0.2%), 50d 62.49 (-3.9%), 200d 66.10 (-9.1%); 50d below 200d
Momentum: RSI(14) 46.5 | MACD -0.872 vs signal -0.907 (histogram 0.036)
Returns: 1d +1.0% | 5d +1.9% | 1m +3.6% | 3m -13.1%
52-week range: 56.26 - 81.60 (now 15.0% of the way up)
Volatility: ATR(14) 1.39 (2.3% of price) | annualised 20d 32.9%
Volume: 0.07x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 7.90M | fund size: 474.55M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VanEck Gold Miners ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ade5714482ebdbc199bd7ee6183&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvaneck-gold-miners-etf-us92189f1066&c=3954378611205053520&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live VanEck Gold Miners ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.85 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 78.03 (-2.8%), 50d 80.75 (-6.1%), 200d 86.28 (-12.1%); 50d below 200d
Momentum: RSI(14) 43.7 | MACD -1.098 vs signal -0.954 (histogram -0.143)
Returns: 1d -1.6% | 5d -0.1% | 1m +5.3% | 3m -22.5%
52-week range: 68.40 - 115.84 (now 15.7% of the way up)
Volatility: ATR(14) 3.02 (4.0% of price) | annualised 20d 51.3%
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
Weighted price target: +23.8% above the current prices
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
Share count change: 1 week: +1.8% (434.66M) over 7d | 1 month: +5.8% (1.32B) over 30d | 3 months: -3.4% (-847.18M) over 91d
Shares outstanding: 317.64M | fund size: 24.09B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares Expanded Tech-Software Sector ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293abd0d9241358c84a2bff63cc830&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-expanded-tech-software-sector-etf-us4642875151&c=7297180070538033476&mkt=en-us)  
  <sub>Insider, 18h ago</sub>  
  Live iShares Expanded Tech-Software Sector ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Software ETFs to Buy as SaaSpocalypse Risk Returns Amid Rising Debt](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293abd0d9241358c84a2bff63cc830&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fsoftware-etfs-buy-saaspocalypse-risk-130300247.html&c=17183467931983291119&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  A $270B debt crunch threatens leveraged software firms, dividing the sector. Discover 3 top software ETFs built to capture AI upside safely. Key Takeaways ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 105.46 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 99.22 (+6.3%), 50d 102.17 (+3.2%), 200d 96.08 (+9.8%); 50d above 200d
Momentum: RSI(14) 61.0 | MACD 0.266 vs signal -0.625 (histogram 0.891)
Returns: 1d +1.0% | 5d +9.9% | 1m +9.7% | 3m -1.2%
52-week range: 74.67 - 112.67 (now 81.0% of the way up)
Volatility: ATR(14) 3.07 (2.9% of price) | annualised 20d 32.7%
Volume: 0.07x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 12.50M | fund size: 1.32B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Gold Rate Today In Bangalore: December 21, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b07a5c6475b8cf4772b415cfc31&url=https%3a%2f%2fwww.forbes.com%2fadvisor%2fin%2finvesting%2fgold%2fgold-rate-in-india%2fbangalore%2f&c=7653360820676892640&mkt=en-us)  
  <sub>Forbes, 13h ago</sub>  
  The price of gold differs across cities and states within India. Forbes Advisor has put together the gold price of one and 10 grams of 24-Carat and 22-Carat pure gold in Bangalore today, as of 9:35 am ...
- [Top 10 ETFs in India for Your 2027 Watchlist](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b07a5c6475b8cf4772b415cfc31&url=https%3a%2f%2fwww.equitymaster.com%2fdetail.asp%3fdate%3d12%2f21%2f2026%26story%3d2&c=6664584048263256543&mkt=en-us)  
  <sub>equitymaster.com, 23h ago</sub>  
  That also means an ETF cannot protect you from its own market. 2026 has been a clear example. A year ago, our list of top ETFs was led by gold and silver. Since then, gold in India has fallen from ...
- [Gold price dip sparks buying spree in India: 3 surprising takeaways from the WGC report](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b07a5c6475b8cf4772b415cfc31&url=https%3a%2f%2fupstox.com%2fnews%2fpersonal-finance%2fcommodities%2fgold-price-dip-sparks-buying-spree-in-india-3-surprising-takeaways-from-the-wgc-report%2farticle-205334%2f&c=6861681981961167855&mkt=en-us)  
  <sub>Upstox, 15h ago</sub>  
  Indian gold buyers stepped up purchases in November despite falling prices. Explore 3 WGC findings on jewellery, ₹9,080 crore ETF inflows and digital gold.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.42 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 52.89 (-0.9%), 50d 50.63 (+3.5%), 200d 49.14 (+6.7%); 50d above 200d
Momentum: RSI(14) 51.8 | MACD 0.538 vs signal 0.739 (histogram -0.201)
Returns: 1d -0.9% | 5d -1.7% | 1m +0.8% | 3m +8.6%
52-week range: 45.42 - 54.56 (now 76.6% of the way up)
Volatility: ATR(14) 0.52 (1.0% of price) | annualised 20d 13.7%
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
Weighted price target: +16.2% above the current prices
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
Share count change: 1 week: -1.2% (-94.48M) over 7d | 1 month: +27.2% (1.61B) over 30d | 3 months: +1.4% (103.92M) over 91d
Shares outstanding: 143.64M | fund size: 7.53B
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 74.23 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 71.80 (+3.4%), 50d 70.50 (+5.3%), 200d 74.89 (-0.9%); 50d below 200d
Momentum: RSI(14) 58.8 | MACD 0.639 vs signal 0.564 (histogram 0.075)
Returns: 1d +1.3% | 5d +2.0% | 1m +8.8% | 3m +4.1%
52-week range: 66.17 - 84.41 (now 44.2% of the way up)
Volatility: ATR(14) 1.59 (2.1% of price) | annualised 20d 26.1%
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
Weighted price target: +14.6% above the current prices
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
Share count change: 1 week: +1.3% (157.84M) over 7d | 1 month: -6.8% (-880.49M) over 30d | 3 months: +158.4% (7.45B) over 91d
Shares outstanding: 163.65M | fund size: 12.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming ITA)

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 78.67 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 80.64 (-2.4%), 50d 81.26 (-3.2%), 200d 82.04 (-4.1%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -1.152 vs signal -0.781 (histogram -0.371)
Returns: 1d +0.4% | 5d +0.1% | 1m -2.7% | 3m -1.8%
52-week range: 72.18 - 90.01 (now 36.4% of the way up)
Volatility: ATR(14) 1.60 (2.0% of price) | annualised 20d 23.7%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.82 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 2.80M | fund size: 220.28M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming IYT)

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.58 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 65.41 (-7.4%), 50d 69.08 (-12.3%), 200d 70.75 (-14.4%); 50d below 200d
Momentum: RSI(14) 22.4 | MACD -2.672 vs signal -2.263 (histogram -0.410)
Returns: 1d -1.0% | 5d -1.6% | 1m -12.5% | 3m -14.9%
52-week range: 60.24 - 77.93 (now 1.9% of the way up)
Volatility: ATR(14) 1.32 (2.2% of price) | annualised 20d 18.3%
Volume: 0.07x the 20-day average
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
Weighted price target: +36.5% above the current prices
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
Share count change: 1 week: +4.0% (151.72M) over 7d | 1 month: +15.9% (544.15M) over 30d | 3 months: +18.9% (629.85M) over 91d
Shares outstanding: 65.51M | fund size: 3.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 6 headline(s), none naming KRE)

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Al Rajhi Capital Cuts SAL Saudi Logistics PT, Keeps Neutral Rating](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b19a4e74ef696065df2bad90e00&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fal-rajhi-capital-cuts-sal-saudi-logistics-pt-keeps-neutral-rating-ce7850d3d88ef72d&c=1088907139650678293&mkt=en-us)  
  <sub>MarketScreener, 9h ago</sub>  
  Arqaam Capital Lifts AL Saudi Logistics Services' PT, Keeps at Buy MT Nov. 06 Riyad Capital Upgrades SAL Saudi Logistics Services to Buy MT Nov. 03 Tadawul Equities Fall on Tuesday as Renewed US-Iran ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.94 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 34.91 (-2.8%), 50d 34.99 (-3.0%), 200d 37.34 (-9.1%); 50d below 200d
Momentum: RSI(14) 35.9 | MACD -0.382 vs signal -0.226 (histogram -0.155)
Returns: 1d -0.6% | 5d -2.1% | 1m -3.5% | 3m -9.1%
52-week range: 33.48 - 40.63 (now 6.4% of the way up)
Volatility: ATR(14) 0.35 (1.0% of price) | annualised 20d 15.5%
Volume: 0.10x the 20-day average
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
Weighted price target: +20.1% above the current prices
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
Share count change: 1 week: +4.2% (22.68M) over 7d | 1 month: +6.0% (31.51M) over 30d | 3 months: -3.3% (-19.16M) over 91d
Shares outstanding: 16.47M | fund size: 558.85M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [China keeps benchmark lending rates unchanged at record lows for 19th straight month](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b05c1634cea9f3b8f9a9d60701b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fchina-keeps-benchmark-lending-rates-unchanged-at-record-lows-for-19th-straight-month%2far-AA2k0OXk&c=1690224401005505191&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 18h ago</sub>  
  The People's Bank of China held its benchmark lending rates at record lows for the 19th consecutive month in December 2026, matching market expectations. The one-year loan prime rate (LPR) remained at ...
- [Asia markets rise on Wall Street momentum; China keeps LPRs unchanged](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b05c1634cea9f3b8f9a9d60701b&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4684886-asia-markets-rise-on-wall-street-momentum-china-keeps-lprs-unchanged&c=12085923675225403948&mkt=en-us)  
  <sub>Seeking Alpha, 16h ago</sub>  
  Asian equities traded higher on Monday, tracking Friday’s gains on Wall Street as investors digested steady monetary policy from China.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.75 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 46.92 (-0.4%), 50d 48.75 (-4.1%), 200d 53.48 (-12.6%); 50d below 200d
Momentum: RSI(14) 43.9 | MACD -0.699 vs signal -0.775 (histogram 0.076)
Returns: 1d +0.7% | 5d -0.1% | 1m -0.6% | 3m -13.8%
52-week range: 45.88 - 64.26 (now 4.7% of the way up)
Volatility: ATR(14) 0.66 (1.4% of price) | annualised 20d 20.6%
Volume: 0.07x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.39 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +64.2% above the current prices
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
Share count change: 1 week: +0.2% (8.64M) over 7d | 1 month: +2.6% (139.53M) over 30d | 3 months: -3.3% (-185.09M) over 91d
Shares outstanding: 116.54M | fund size: 5.45B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Chip Stocks Are the Cheapest vs. the Market in 30 Years](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293aba57fa4ee9b36ae8530c8a61f3&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f20%2fchip-stocks-are-the-cheapest-vs-the-market-in-30-years%2f&c=12550848438457378358&mkt=en-us)  
  <sub>24/7 Wall St., 29h ago</sub>  
  A Nomura strategist says the selloff has gone too far and sees a buying opportunity, while Bank of America warns of more pain. The fund data tells a messier story, and one catch could matter more than ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 462.36 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 440.58 (+4.9%), 50d 484.92 (-4.7%), 200d 528.55 (-12.5%); 50d below 200d
Momentum: RSI(14) 51.8 | MACD -8.895 vs signal -16.531 (histogram 7.636)
Returns: 1d -1.8% | 5d +11.4% | 1m +3.3% | 3m -23.9%
52-week range: 356.23 - 668.91 (now 33.9% of the way up)
Volatility: ATR(14) 22.98 (5.0% of price) | annualised 20d 83.8%
Volume: 0.09x the 20-day average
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
Weighted price target: +48.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 11.67M | fund size: 5.40B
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.90 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 28.84 (-3.3%), 50d 30.48 (-8.5%), 200d 37.15 (-24.9%); 50d below 200d
Momentum: RSI(14) 37.3 | MACD -0.894 vs signal -0.870 (histogram -0.024)
Returns: 1d +0.1% | 5d -3.7% | 1m -8.7% | 3m -25.3%
52-week range: 27.06 - 43.74 (now 5.1% of the way up)
Volatility: ATR(14) 0.55 (2.0% of price) | annualised 20d 28.8%
Volume: 0.13x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 15.65M | fund size: 436.69M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 6 headline(s), none naming TUR)

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 94.93 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 95.35 (-0.4%), 50d 94.50 (+0.5%), 200d 95.07 (-0.2%); 50d below 200d
Momentum: RSI(14) 48.7 | MACD 0.147 vs signal 0.226 (histogram -0.079)
Returns: 1d -1.1% | 5d +0.1% | 1m +1.6% | 3m +1.4%
52-week range: 87.00 - 100.95 (now 56.8% of the way up)
Volatility: ATR(14) 1.34 (1.4% of price) | annualised 20d 13.2%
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
Weighted price target: +11.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 93d
Shares outstanding: 370.18M | fund size: 35.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming VNQ)

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XBI: Assessing Biotech Apocalypse Risks As Anthropic Focuses On Biology](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ab2b4204126b48524ac5355a7f2&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979376-xbi-assessing-biotech-apocalypse-risks-as-anthropic-focuses-on-biology&c=16691310240357575644&mkt=en-us)  
  <sub>Seeking Alpha, 12h ago</sub>  
  XBI's biotech holdings could face volatility if Anthropic advances biology research, but its exposure may be lower than GNOM's gene-editing focus.
- [State Street SPDR S&P Biotech ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ab2b4204126b48524ac5355a7f2&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fspdr-sp-biotech-etf-us78464a8707&c=11712111735741111465&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live State Street SPDR S&P Biotech ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Gilead’s $7.8B cancer bet, 3 FDA deadlines and a new S&P 500 entrant — biotech stocks to watch this week](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ab2b4204126b48524ac5355a7f2&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fgilead-s-78b-cancer-bet-3-fda-deadlines-and-a-new-s-p-500-entrant-biotech-stocks-to-watch-this-week%2far-AA2k15zl&c=1207010657799853577&mkt=en-us)  
  <sub>Stocktwits on MSN, 20h ago</sub>  
  Roivant will join the S&P 500 on Monday, while Alnylam and Dexcom will exit the Nasdaq-100. ・NeOnc will outline how early clinical trial results could support accelerated FDA approval for its brain ...
- [SA Asks: Which biotechs are most likely to be acquired near term?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ab2b4204126b48524ac5355a7f2&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4684875-sa-asks-which-biotechs-are-most-likely-to-be-acquired-near-term&c=1884401221649874714&mkt=en-us)  
  <sub>Seeking Alpha, 27h ago</sub>  
  Seeking Alpha analysts flag Legend Biotech, Parabilis. and Neurocrine as possible acquisition targets in 2027. Read more here.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 158.77 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 158.54 (+0.2%), 50d 153.97 (+3.1%), 200d 146.73 (+8.2%); 50d above 200d
Momentum: RSI(14) 53.5 | MACD 1.194 vs signal 1.401 (histogram -0.207)
Returns: 1d +0.2% | 5d +1.9% | 1m +10.2% | 3m -1.9%
52-week range: 118.78 - 169.55 (now 78.8% of the way up)
Volatility: ATR(14) 4.03 (2.5% of price) | annualised 20d 35.9%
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
Weighted price target: -3.1% above the current prices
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
Share count change: 1 week: -2.5% (-273.10M) over 7d | 1 month: -10.0% (-1.19B) over 30d | 3 months: -8.5% (-999.11M) over 91d
Shares outstanding: 67.70M | fund size: 10.75B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Homebuilders ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ada53364f1dad245c351954e119&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2fxhb-stock&c=6905098400152254466&mkt=en-us)  
  <sub>Business Insider, 10h ago</sub>  
  Latest quote: 96.26 +0.33 (+0.34%) No data available Try again later Snapshot Updated Dec 21, 2026 07:15:00 AM ET Historical Prices No data available Try again later Key Figures No data available Try ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.61 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 100.34 (-4.7%), 50d 99.82 (-4.2%), 200d 102.80 (-7.0%); 50d below 200d
Momentum: RSI(14) 39.1 | MACD -1.335 vs signal -0.565 (histogram -0.769)
Returns: 1d -0.3% | 5d -2.7% | 1m -2.3% | 3m -3.8%
52-week range: 92.84 - 121.36 (now 9.7% of the way up)
Volatility: ATR(14) 2.38 (2.5% of price) | annualised 20d 28.0%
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
Weighted price target: +7.4% above the current prices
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
Share count change: 1 week: +4.0% (58.76M) over 7d | 1 month: -2.2% (-34.42M) over 30d | 3 months: +17.1% (224.30M) over 91d
Shares outstanding: 16.10M | fund size: 1.54B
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 48.61 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 50.43 (-3.6%), 50d 51.08 (-4.8%), 200d 51.02 (-4.7%); 50d above 200d
Momentum: RSI(14) 39.6 | MACD -0.769 vs signal -0.503 (histogram -0.266)
Returns: 1d -0.7% | 5d -1.0% | 1m -1.6% | 3m -3.8%
52-week range: 45.35 - 53.90 (now 38.1% of the way up)
Volatility: ATR(14) 0.98 (2.0% of price) | annualised 20d 26.3%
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
Weighted price target: +15.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 71.92M | fund size: 3.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 6 headline(s), none naming XLB)

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 115.63 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 109.41 (+5.7%), 50d 107.51 (+7.6%), 200d 111.30 (+3.9%); 50d below 200d
Momentum: RSI(14) 65.6 | MACD 1.554 vs signal 1.016 (histogram 0.538)
Returns: 1d +1.4% | 5d +6.2% | 1m +12.5% | 3m +1.8%
52-week range: 99.90 - 120.08 (now 77.9% of the way up)
Volatility: ATR(14) 2.41 (2.1% of price) | annualised 20d 24.2%
Volume: 0.08x the 20-day average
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
Weighted price target: +19.4% above the current prices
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
Share count change: 1 week: -1.4% (-342.07M) over 7d | 1 month: -0.6% (-140.39M) over 30d | 3 months: +2.0% (462.80M) over 91d
Shares outstanding: 202.54M | fund size: 23.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 6 headline(s), none naming XLC)

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Crude oil prices today: What’s driving WTI and what investors should watch next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293aa4988c4fdfacd614fda137c8c9&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fcrude-oil-prices-today-what-s-driving-wti-and-what-investors-should-watch-next%2far-AA2k3zNs&c=1025712176585653015&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 8h ago</sub>  
  Quick ReadConocoPhillips (NYSE:COP) can withstand cheaper oil, with a free cash flow breakeven in the mid-$40s WTI against crude near $78.Tanker attacks sparked a late rebound, but the IEA's surplus ...
- [Ten energy stocks with the best dividend growth grades heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293aa4988c4fdfacd614fda137c8c9&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4684979-ten-energy-stocks-with-the-best-dividend-growth-grades-heading-into-2027&c=17912270555755475126&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  Seeking Alpha gives 10 energy stocks A or A+ dividend growth grades; EOG Resources, International Seaways, Texas Pacific Land and Valero earn A+.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.88 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 60.86 (-1.6%), 50d 63.72 (-6.0%), 200d 60.31 (-0.7%); 50d above 200d
Momentum: RSI(14) 43.9 | MACD -1.224 vs signal -1.124 (histogram -0.099)
Returns: 1d -0.3% | 5d +2.7% | 1m -1.7% | 3m -3.1%
52-week range: 44.13 - 70.02 (now 60.8% of the way up)
Volatility: ATR(14) 1.30 (2.2% of price) | annualised 20d 26.8%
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
Weighted price target: +18.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 186.42M | fund size: 11.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [JPMorgan says US bank and cyclical stock sell-off excessively prices in a recession risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293aa9f61f440c9f625ae670e64abe&url=https%3a%2f%2fwww.thechronicle.com.au%2fbusiness%2fjpmorgan-says-us-bank-and-cyclical-stock-selloff-excessively-prices-in-a-recession-risk%2fnews-story%2f76951af76369609e895312c2cbac694d&c=16447292626187381243&mkt=en-us)  
  <sub>The Chronicle, 8h ago</sub>  
  “The drawdown in cyclical stocks, including banks, has been so severe that markets likely already price in a high probability of recession. As a result, further downside in cyclical equities may be ...
- [Wall Street Is Pricing in Nearly 45% Recession Risk, Far Above Economists’ 26% Forecast, JPMorgan Says — Here's What Bank Stocks Signal](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293aa9f61f440c9f625ae670e64abe&url=https%3a%2f%2ffinance.yahoo.com%2feconomy%2farticles%2fwall-street-pricing-nearly-45-190007901.html&c=13911976635127349199&mkt=en-us)  
  <sub>Yahoo Finance, 28h ago</sub>  
  Quick Read JPMorgan strategists estimate that stock and commodity markets are pricing in a 40% to 45% chance of a U.S. recession, well above the 26% probability projected by economists in the latest ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.81 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 55.54 (-1.3%), 50d 56.18 (-2.4%), 200d 54.37 (+0.8%); 50d above 200d
Momentum: RSI(14) 45.3 | MACD -0.665 vs signal -0.546 (histogram -0.119)
Returns: 1d -0.2% | 5d +2.1% | 1m -1.4% | 3m +0.0%
52-week range: 47.81 - 59.20 (now 61.5% of the way up)
Volatility: ATR(14) 0.90 (1.6% of price) | annualised 20d 18.7%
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
Ratings by weight: buy 69.5% | hold 30.5% | sell 0.0% (mean 2.00 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 883.44M | fund size: 48.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [These industrials stocks earn top A+ dividend growth grades heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ac3868f4c45a5a123d9507c19fc&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685098-these-industrials-stocks-earn-top-a-dividend-growth-grades-heading-into-2027&c=10262955975756574001&mkt=en-us)  
  <sub>Seeking Alpha, 8h ago</sub>  
  Seeking Alpha ranks 21 industrial stocks A+ for dividend growth heading into 2027, based on the consistency and size of dividend increases.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 166.48 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 165.46 (+0.6%), 50d 166.38 (+0.1%), 200d 172.37 (-3.4%); 50d below 200d
Momentum: RSI(14) 52.0 | MACD -0.768 vs signal -0.776 (histogram 0.008)
Returns: 1d +0.3% | 5d +2.7% | 1m +3.2% | 3m -2.2%
52-week range: 155.12 - 186.51 (now 36.2% of the way up)
Volatility: ATR(14) 3.14 (1.9% of price) | annualised 20d 26.6%
Volume: 0.04x the 20-day average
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
Weighted price target: +20.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 136.63M | fund size: 22.75B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The Zacks Analyst Blog Highlights BOTZ, ROBO, KOID, ROBT, BOTT and XLK](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ab5c33643b0b15a21015fd5493f&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fzacks-analyst-blog-highlights-botz-085600953.html&c=16371719221216346201&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  Robotics ETFs BOTZ, ROBO, KOID, ROBT and BOTT could benefit from rising humanoid robot adoption, government support and expanding AI-driven automation in 2027.
- [Is this the start of a Santa Claus rally? ETFs in focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ab5c33643b0b15a21015fd5493f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fis-this-the-start-of-a-santa-claus-rally-etfs-in-focus%2far-AA2k3rGN&c=12354395964445376479&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 11h ago</sub>  
  Technology stocks staged a strong comeback on Thursday, led by NVIDIA NVDA, whose shares surged nearly 12% on the day and 2.5% on Friday. Thanks to the weekend tech revival, the Dow Jones Industrial ...
- [Nvidia shareholders reportedly push for easier director removal, greater lobbying disclosure amid board scrutiny](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ab5c33643b0b15a21015fd5493f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fnvidia-shareholders-reportedly-push-for-easier-director-removal-greater-lobbying-disclosure-amid-board-scrutiny%2far-AA2k39kK&c=17675939368093379182&mkt=en-us)  
  <sub>Stocktwits on MSN, 10h ago</sub>  
  Nvidia's board reinstated Jensen Huang after weighing national security concerns and alternative CEO candidates. ・Lawmakers said they would compel testimony from Nvidia's board chair. ・Activist John ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 168.29 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 160.32 (+5.0%), 50d 170.74 (-1.4%), 200d 173.30 (-2.9%); 50d below 200d
Momentum: RSI(14) 55.0 | MACD -1.817 vs signal -3.727 (histogram 1.911)
Returns: 1d +0.0% | 5d +9.9% | 1m +4.7% | 3m -14.3%
52-week range: 127.50 - 202.00 (now 54.8% of the way up)
Volatility: ATR(14) 5.39 (3.2% of price) | annualised 20d 50.3%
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
Weighted price target: +30.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 93d
Shares outstanding: 272.06M | fund size: 45.78B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The AI Layoffs Reached the Stocks You Bought for Safety](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293acef8e246838400f003f422d969&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-ai-layoffs-reached-the-stocks-you-bought-for-safety-2612%2f&c=17075004102437897031&mkt=en-us)  
  <sub>ainvest, 20h ago</sub>  
  Procter & Gamble and Allstate are citing AI-related job cuts while their shares rose 21.6% and 23.1% in 2026, respectively.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 87.57 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 90.47 (-3.2%), 50d 89.67 (-2.3%), 200d 85.26 (+2.7%); 50d above 200d
Momentum: RSI(14) 39.3 | MACD -0.519 vs signal -0.020 (histogram -0.499)
Returns: 1d -1.8% | 5d -1.7% | 1m -2.5% | 3m +5.9%
52-week range: 76.62 - 92.68 (now 68.2% of the way up)
Volatility: ATR(14) 1.44 (1.6% of price) | annualised 20d 15.8%
Volume: 0.07x the 20-day average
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
Weighted price target: +10.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 210.17M | fund size: 18.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Utilities Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ad1c65547d7abb5853cb62f61fc&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-utilities-select-sector-spdr-etf-us81369y8865&c=2952486274783004614&mkt=en-us)  
  <sub>Insider, 16h ago</sub>  
  Live State Street Utilities Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Pinnacle West: Data Centers Are A Tailwind, But Bond Market Is A Risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293ad1c65547d7abb5853cb62f61fc&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979339-pinnacle-west-data-centers-are-a-tailwind-but-bond-market-is-a-risk&c=8565279471860008924&mkt=en-us)  
  <sub>Seeking Alpha, 16h ago</sub>  
  Pinnacle West projects 8%-10% weather-normalized electricity sales growth, while data center financing constraints could weaken its growth outlook.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 42.50 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 43.28 (-1.8%), 50d 43.06 (-1.3%), 200d 44.05 (-3.5%); 50d below 200d
Momentum: RSI(14) 44.5 | MACD -0.224 vs signal -0.083 (histogram -0.141)
Returns: 1d -1.1% | 5d +0.8% | 1m -1.2% | 3m +4.9%
52-week range: 39.25 - 47.73 (now 38.3% of the way up)
Volatility: ATR(14) 0.64 (1.5% of price) | annualised 20d 17.3%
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
Weighted price target: +13.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 163.27M | fund size: 6.94B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 176.78 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 181.22 (-2.5%), 50d 181.52 (-2.6%), 200d 163.30 (+8.3%); 50d above 200d
Momentum: RSI(14) 40.6 | MACD -1.338 vs signal -0.586 (histogram -0.753)
Returns: 1d -0.7% | 5d -0.9% | 1m -0.4% | 3m +4.1%
52-week range: 142.84 - 189.66 (now 72.5% of the way up)
Volatility: ATR(14) 3.03 (1.7% of price) | annualised 20d 19.2%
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
Weighted price target: +17.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 197.42M | fund size: 34.90B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming XLV)

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [International Paper stock: Is IP underperforming the consumer discretionary sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293acb27a5440fb2bf5ead45889486&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2finternational-paper-stock-is-ip-underperforming-the-consumer-discretionary-sector%2far-AA2k2Flp&c=16240056594893788329&mkt=en-us)  
  <sub>Barchart on MSN, 11h ago</sub>  
  With more than 125 years of manufacturing experience, International Paper Company (IP) is a global leader in fiber-based packaging, recycling, and sustainable solutions. The company transforms ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 117.95 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 117.51 (+0.4%), 50d 116.83 (+1.0%), 200d 115.44 (+2.2%); 50d above 200d
Momentum: RSI(14) 53.2 | MACD -0.387 vs signal -0.264 (histogram -0.123)
Returns: 1d +0.2% | 5d +2.2% | 1m +1.8% | 3m +5.0%
52-week range: 105.66 - 124.52 (now 65.2% of the way up)
Volatility: ATR(14) 2.26 (1.9% of price) | annualised 20d 23.2%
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
Weighted price target: +12.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 120.25M | fund size: 14.18B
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.74 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 10.81 (-0.6%), 50d 11.23 (-4.3%), 200d 10.49 (+2.4%); 50d above 200d
Momentum: RSI(14) 46.2 | MACD -0.116 vs signal -0.142 (histogram 0.027)
Returns: 1d -0.8% | 5d +0.4% | 1m +4.1% | 3m -4.2%
52-week range: 9.02 - 12.47 (now 49.9% of the way up)
Volatility: ATR(14) 0.18 (1.7% of price) | annualised 20d 26.2%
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
Cost of holding this fund instead of sugar itself: -8.2% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -4.2%, commodity +0.6%, gap -4.8% | 6 months: fund +16.2%, commodity +31.9%, gap -15.7% | 12 months: fund +14.0%, commodity +22.2%, gap -8.2%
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
Share count change: 1 week: -1.7% (-657.71K) over 7d | 1 month: -32.2% (-18.62M) over 30d | 3 months: -28.7% (-15.78M) over 91d
Shares outstanding: 3.65M | fund size: 39.15M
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 17.11 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 17.11 (-0.0%), 50d 17.37 (-1.5%), 200d 18.11 (-5.5%); 50d below 200d
Momentum: RSI(14) 49.0 | MACD -0.169 vs signal -0.170 (histogram 0.002)
Returns: 1d +1.7% | 5d +1.5% | 1m +0.2% | 3m -14.4%
52-week range: 16.47 - 20.29 (now 16.8% of the way up)
Volatility: ATR(14) 0.23 (1.3% of price) | annualised 20d 15.4%
Volume: 0.24x the 20-day average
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
Cost of holding this fund instead of corn itself: -4.9% a year -- a steady drag
Measured: 3 months: fund -14.4%, commodity -16.5%, gap +2.1% | 6 months: fund +2.2%, commodity +9.4%, gap -7.2% | 12 months: fund -4.1%, commodity +0.8%, gap -4.9%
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
Share count change: 1 week: +1.3% (1.73M) over 7d | 1 month: +29.6% (31.46M) over 30d | 3 months: -2.6% (-3.71M) over 91d
Shares outstanding: 8.05M | fund size: 137.67M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 8 headline(s), none naming CORN)

### Copper (CPER) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [He Moves $300,000 of His 401(k) Out of Stocks and Into Copper to Escape the AI Hype. Copper Sinks Nearly 20% Anyway, Because the Metal Was Riding the Same Bet](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b2e311045aaaa6f84518fbb0a12&url=https%3a%2f%2f247wallst.com%2fpersonal-finance%2f2026%2f12%2f20%2fhe-moves-300000-of-his-401k-out-of-ai-stocks-and-into-copper-to-escape-the-hype-copper-sinks-nearly-20-anyway-because-the-metal-was-riding-the-same-bet%2f&c=1985176785809903493&mkt=en-us)  
  <sub>24/7 Wall St., 26h ago</sub>  
  A nervous 61-year-old thought he had found the one asset that sat a world away from AI stocks. Then a selloff showed what that metal was quietly wired into, and what the label on his fund never told ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.61 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 32.83 (-0.7%), 50d 36.06 (-9.6%), 200d 37.61 (-13.3%); 50d below 200d
Momentum: RSI(14) 40.9 | MACD -1.042 vs signal -1.200 (histogram 0.158)
Returns: 1d +0.7% | 5d +3.6% | 1m -3.4% | 3m -21.3%
52-week range: 31.47 - 41.43 (now 11.4% of the way up)
Volatility: ATR(14) 0.70 (2.1% of price) | annualised 20d 30.0%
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
Measured: 3 months: fund -21.3%, commodity -18.9%, gap -2.4% | 6 months: fund -12.6%, commodity -10.7%, gap -1.9% | 12 months: fund -2.0%, commodity +2.2%, gap -4.1%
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
Share count change: 1 week: +1.2% (5.90M) over 7d | 1 month: -19.0% (-113.92M) over 30d | 3 months: -22.5% (-141.08M) over 91d
Shares outstanding: 14.91M | fund size: 486.20M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold ETF GLD Hits Largest Single-Day Inflow of the Year Amid Options Expiry](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b2a760d43c1923333854d3fbc98&url=https%3a%2f%2fwww.kucoin.com%2fnews%2fflash%2fgold-etf-gld-hits-largest-single-day-inflow-of-the-year-amid-options-expiry&c=6519662242040156761&mkt=en-us)  
  <sub>kucoin, 23h ago</sub>  
  ME News reports that on December 21 (UTC+8), last Friday, the world’s largest gold ETF, SPDR Gold Shares (GLD), closed down 1.53%, yet its gold holdings increas ...
- [Gold Up or Down in 15 Minutes? The Tape Says Coin Flip](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b2a760d43c1923333854d3fbc98&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fgold-up-or-down-in-15-minutes-the-tape-says-coin-flip-2612%2f&c=13427286401486109050&mkt=en-us)  
  <sub>ainvest, 15h ago</sub>  
  SPDR Gold Shares ETF (GLD) 15-minute moves are near a coin flip: 48.1% of 744 bars rose, averaging 0.14% absolute moves.
- [Billionaire Ray Dalio called gold ‘risk-reducing and return-enhancing’ in 2019. $100,000 in gold then is now about $252,000, and it barely slipped in the 2020 crash](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b2a760d43c1923333854d3fbc98&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fbillionaire-ray-dalio-called-gold-risk-reducing-and-return-enhancing-in-2019-100000-in-gold-then-is-now-about-252000-and-it-barely-slipped-in-the-2020-crash%2far-AA2k0dX8&c=13188875626733680170&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 23h ago</sub>  
  Quick ReadIn a July 2019 LinkedIn essay, Ray Dalio said adding gold would be both risk-reducing and return-enhancing.$100,000 in SPDR Gold Shares (GLD) on July 17, 2019 grew to about $252,000 by the ...
- [Größter Gold-ETF: Weitere 600 Millionen Dollar fließen zu](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b2a760d43c1923333854d3fbc98&url=https%3a%2f%2fwww.goldreporter.de%2fgold-etf-gld-weitere-zufluesse-goldpreis-erholung%2fetf%2f264016%2f&c=18149692767468573018&mkt=en-us)  
  <sub>Goldreporter, 13h ago</sub>  
  Beim größten Gold-ETF setzt sich der Bestandsaufbau fort. Seit dem 9. Dezember flossen netto 600 Millionen US-Dollar zu – trotz erneuter Goldpreis-Schwäche.
- [国际金价震荡下行，黄金ETF逆势大幅加仓，对金价有什么影响？](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b2a760d43c1923333854d3fbc98&url=https%3a%2f%2fwww.sohu.com%2fa%2f1117911360_120817609&c=568458006019438777&mkt=en-us)  
  <sub>搜狐, 15h ago</sub>  
  我们知道周五国际金价,也就是纽约期货黄金,价格大幅回落1.59%;但是黄金ETF持仓却逆势加仓,说明什么问题? SPDR Gold Trust作为全球最大的黄金ETF机构持仓量为1039.205吨,18日较前一个交易日增加14.245吨。这也是今年单日最大持仓的增加。 SPDR Gold Trust,市场一般直接叫GLD(产品名称SPDR Gold Shares),是全球知名度最高、规模最大的实物 ...
- [黄金ETF创年内最大单日增持，而链上多空巨鲸在看3400美元区间](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b293b2a760d43c1923333854d3fbc98&url=https%3a%2f%2fwww.theblockbeats.info%2fflash%2f383940&c=13835208577943984203&mkt=en-us)  
  <sub>theblockbeats, 21h ago</sub>  
  BlockBeats 消息，12 月 21 日，上周五，全球最大黄金 ETF SPDR Gold Shares（GLD）收跌 1.53%，持金量却逆势增加 14.24 吨至 1,039.20 吨，创年内最大单日增持纪录，新增份额按净值折合约 16.62 亿美元。 不过，这笔增持恰逢美股期权到期日。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 332.01 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 337.28 (-1.6%), 50d 354.61 (-6.4%), 200d 392.75 (-15.5%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -4.953 vs signal -5.457 (histogram 0.504)
Returns: 1d -0.6% | 5d -1.0% | 1m -0.9% | 3m -17.0%
52-week range: 322.87 - 495.90 (now 5.3% of the way up)
Volatility: ATR(14) 7.16 (2.2% of price) | annualised 20d 28.5%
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
Cost of holding this fund instead of gold itself: -0.1% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -17.0%, commodity -16.8%, gap -0.2% | 6 months: fund -12.0%, commodity -12.3%, gap +0.3% | 12 months: fund -16.7%, commodity -16.6%, gap -0.1%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 260.30M | fund size: 86.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 37.92 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 39.33 (-3.6%), 50d 44.10 (-14.0%), 200d 57.48 (-34.0%); 50d below 200d
Momentum: RSI(14) 39.3 | MACD -1.549 vs signal -1.724 (histogram 0.175)
Returns: 1d -1.5% | 5d +0.5% | 1m -4.3% | 3m -37.6%
52-week range: 36.84 - 105.60 (now 1.6% of the way up)
Volatility: ATR(14) 1.54 (4.1% of price) | annualised 20d 55.7%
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
Cost of holding this fund instead of silver itself: -1.7% a year -- a steady drag
Measured: 3 months: fund -37.6%, commodity -35.7%, gap -1.8% | 6 months: fund -31.9%, commodity -31.7%, gap -0.3% | 12 months: fund -36.1%, commodity -34.4%, gap -1.7%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 341.45M | fund size: 12.95B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming SLV)

### Soybeans (SOYB) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.07 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 26.32 (+2.8%), 50d 26.23 (+3.2%), 200d 25.63 (+5.6%); 50d above 200d
Momentum: RSI(14) 64.6 | MACD 0.109 vs signal 0.039 (histogram 0.069)
Returns: 1d +1.4% | 5d +3.5% | 1m +6.4% | 3m -3.6%
52-week range: 21.71 - 28.14 (now 83.3% of the way up)
Volatility: ATR(14) 0.30 (1.1% of price) | annualised 20d 14.6%
Volume: 0.30x the 20-day average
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
Cost of holding this fund instead of soybeans itself: -0.1% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -3.6%, commodity -2.6%, gap -1.0% | 6 months: fund +11.5%, commodity +15.6%, gap -4.0% | 12 months: fund +22.6%, commodity +22.7%, gap -0.1%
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
Share count change: 1 week: +0.3% (127.73K) over 7d | 1 month: -6.0% (-2.44M) over 30d | 3 months: -13.9% (-6.25M) over 91d
Shares outstanding: 1.43M | fund size: 38.60M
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.16 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 10.31 (-1.4%), 50d 10.15 (+0.1%), 200d 10.75 (-5.5%); 50d below 200d
Momentum: RSI(14) 47.6 | MACD 0.114 vs signal 0.143 (histogram -0.029)
Returns: 1d -0.1% | 5d -7.6% | 1m -1.0% | 3m -6.4%
52-week range: 9.00 - 16.90 (now 14.7% of the way up)
Volatility: ATR(14) 0.43 (4.2% of price) | annualised 20d 61.6%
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
Cost of holding this fund instead of natural gas itself: -5.1% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -6.4%, commodity +18.0%, gap -24.4% | 6 months: fund -11.7%, commodity +11.2%, gap -22.8% | 12 months: fund -15.5%, commodity -10.5%, gap -5.1%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 12.08M | fund size: 122.78M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 6 headline(s), none naming UNG)

### Oil (USO) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 137.87 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 136.33 (+1.1%), 50d 146.37 (-5.8%), 200d 134.53 (+2.5%); 50d above 200d
Momentum: RSI(14) 49.3 | MACD -2.824 vs signal -3.487 (histogram 0.663)
Returns: 1d +0.9% | 5d +6.4% | 1m -0.2% | 3m -4.3%
52-week range: 67.79 - 169.53 (now 68.9% of the way up)
Volatility: ATR(14) 4.08 (3.0% of price) | annualised 20d 42.4%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 119.10M | fund size: 16.42B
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
US Treasury yields: 3-month 4.30% (+0.04 on the week) | 5-year 4.87% (+0.16 on the week) | 10-year 5.03% (+0.17 on the week) | 30-year 5.42% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.14 (+0.22 on the week)
Volatility (VIX): 17.33 (-7.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.34 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 20.88 (-2.6%), 50d 21.86 (-7.0%), 200d 23.55 (-13.6%); 50d below 200d
Momentum: RSI(14) 36.3 | MACD -0.530 vs signal -0.517 (histogram -0.013)
Returns: 1d +1.1% | 5d +0.4% | 1m -5.3% | 3m -21.7%
52-week range: 19.88 - 28.00 (now 5.7% of the way up)
Volatility: ATR(14) 0.35 (1.7% of price) | annualised 20d 15.6%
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
Cost of holding this fund instead of wheat itself: -7.3% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -21.7%, commodity -22.6%, gap +0.9% | 6 months: fund -9.3%, commodity -5.4%, gap -3.9% | 12 months: fund +2.0%, commodity +9.3%, gap -7.3%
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
Share count change: 1 week: +3.0% (6.16M) over 7d | 1 month: -1.6% (-3.47M) over 30d | 3 months: -23.4% (-65.30M) over 91d
Shares outstanding: 10.51M | fund size: 213.80M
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

