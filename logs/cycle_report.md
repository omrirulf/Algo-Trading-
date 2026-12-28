# Daily report

**28 Dec 2026, 16:44 Israel time (14:44 UTC)** · 80 names checked · 0 traded · 73 with a problem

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
| India (INDA) · Sector or country | **Stop raised.** At +0.90R, following the price. Stop-loss raised 52.91 → 52.67. |
| Argentina (ARGT) · Sector or country | **Holding.** +0.32R, holding 74 shares. Stop-loss 70.80. |
| ASML (ASML) · Company | **Holding.** +0.42R, holding 2 shares. Stop-loss 1288.35. |
| Elbit Systems (ESLT) · Company | **Holding.** +2.07R, holding 5 shares. Stop-loss 814.88. |
| HDFC Bank (HDB) · Company | **Holding.** +4.32R, holding 51 shares. Stop-loss 27.66. |
| Royal Bank of Canada (RY) · Company | **Holding.** +0.70R, holding 1 shares. Stop-loss 184.05. |
| US media and communication (XLC) · Sector or country | **Holding.** +2.50R, holding 44 shares. Stop-loss 113.48. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Not Nvidia. Not Taiwan Semi. This Dutch company controls the machines behind every AI chip.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274eed7ec480789c80704f9c7b433&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fnot-nvidia-not-taiwan-semi-this-dutch-company-controls-the-machines-behind-every-ai-chip%2far-AA2kqBTJ&c=3091180498365252792&mkt=en-us)  
  <sub>The Motley Fool on MSN, 28h ago</sub>  
  No AI stocks have the competitive advantages that ASML has.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,368.91 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 1,336.24 (+2.4%), 50d 1,432.89 (-4.5%), 200d 1,591.52 (-14.0%); 50d below 200d
Momentum: RSI(14) 49.7 | MACD -14.724 vs signal -28.510 (histogram 13.786)
Returns: 1d +1.8% | 5d -4.6% | 1m +5.1% | 3m -22.7%
52-week range: 1,066.00 - 1,989.44 (now 32.8% of the way up)
Volatility: ATR(14) 54.52 (4.0% of price) | annualised 20d 48.5%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 527.60B
Valuation: trailing P/E 33.68 | forward P/E 21.37 | P/B 1,175.41 | PEG n/a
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
Price target: mean 1,962.74 (+43.4% vs last close), range 826.19 - 2,807.10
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 585.89 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 567.80 (+3.2%), 50d 598.61 (-2.1%), 200d 782.98 (-25.2%); 50d below 200d
Momentum: RSI(14) 52.8 | MACD -4.433 vs signal -12.512 (histogram 8.079)
Returns: 1d -0.5% | 5d +2.6% | 1m +7.8% | 3m -28.5%
52-week range: 510.45 - 1,064.90 (now 13.6% of the way up)
Volatility: ATR(14) 19.43 (3.3% of price) | annualised 20d 42.8%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 268.10B
Valuation: trailing P/E 22.99 | forward P/E 18.20 | P/B 12.48 | PEG n/a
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
Price target: mean 774.76 (+32.2% vs last close), range 575.00 - 1,013.00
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

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming CAT)

### Elbit Systems (ESLT) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 825.61 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 785.07 (+5.2%), 50d 747.71 (+10.4%), 200d 784.15 (+5.3%); 50d below 200d
Momentum: RSI(14) 63.1 | MACD 33.929 vs signal 29.947 (histogram 3.981)
Returns: 1d -1.0% | 5d -2.6% | 1m +24.7% | 3m +17.2%
52-week range: 571.09 - 1,014.33 (now 57.4% of the way up)
Volatility: ATR(14) 22.83 (2.8% of price) | annualised 20d 24.4%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 38.71B
Valuation: trailing P/E 56.67 | forward P/E 40.53 | P/B 8.46 | PEG n/a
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
Price target: mean 863.80 (+4.6% vs last close), range 739.00 - 945.00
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
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming ESLT)

### Alphabet (Google) (GOOGL) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [SPCX, GOOGL, AMZN, META, INTC—why retail traders couldn’t take their eyes off these stocks last week](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ef55af4e87b8a523dc53e5d3e5&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fspcx-googl-amzn-meta-intc-why-retail-traders-couldn-t-take-their-eyes-off-these-stocks-last-week%2far-AA2kraHT&c=13210512579182671541&mkt=en-us)  
  <sub>Stocktwits on MSN, 20h ago</sub>  
  SpaceX successfully recovered both Starship’s booster and upper stage for the first time last week. ・Google added safety measures to stop Gemini from cracking encryption systems. ・A Dutch court ...
- [Alphabet Burned $9.1 Billion in Q3. February’s Report Has to Show What the 2027 Bill Buys](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ef55af4e87b8a523dc53e5d3e5&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2falphabet-burned-9-1-billion-145009229.html&c=2082956864492623171&mkt=en-us)  
  <sub>Yahoo Finance, 32h ago</sub>  
  Alphabet stock is down 7.1% in 2026, even though Google Cloud revenue jumped 103% last quarter. Capital spending of $51.4 billion pushed free cash flow to -$9.1 billion, the second negative quarter in ...
- [Three New AI Models Were Reportedly Released Every Day In Q4 — But Anthropic, OpenAI, Google And xAI Weren’t The Biggest Developers](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ef55af4e87b8a523dc53e5d3e5&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fthree-new-ai-models-were-reportedly-released-every-day-in-q4%2fcNdMX0dRa9E&c=17915603418670339087&mkt=en-us)  
  <sub>Stocktwits, 16h ago</sub>  
  Artificial intelligence (AI) developers released 228 models in the fourth quarter of 2026, roughly three a day, with Anthropic (ANT), OpenAI, Google (GOOGL) and xAI accounting for just 31 of them as ...
- [Alphabet: My Top AI Hyperscaler Bet For 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ef55af4e87b8a523dc53e5d3e5&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980581-alphabet-my-top-ai-hyperscaler-bet-for-2027&c=828061919173270376&mkt=en-us)  
  <sub>Seeking Alpha, 8h ago</sub>  
  The bull case for Alphabet: cloud grows rapidly and its forward earnings multiple is below 20x; JPMorgan expects sector FCF to turn positive in 2028.
- [After OpenAI and Anthropic, Google Locks Gemini Out of Code-Breaking](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ef55af4e87b8a523dc53e5d3e5&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f28%2fafter-openai-and-anthropic-google-locks-gemini-out-of-code-breaking%2f&c=599346474756968038&mkt=en-us)  
  <sub>24/7 Wall St., 10h ago</sub>  
  Google just joined OpenAI and Anthropic in fencing off Gemini from cracking encryption, but cryptographers say filters can't tell attacker from defender. The written policy may be the real test, and ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 288.08 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 283.38 (+1.7%), 50d 291.40 (-1.1%), 200d 333.82 (-13.7%); 50d below 200d
Momentum: RSI(14) 52.1 | MACD -0.852 vs signal -3.630 (histogram 2.778)
Returns: 1d -1.6% | 5d +2.0% | 1m +5.5% | 3m -16.0%
52-week range: 262.57 - 402.62 (now 18.2% of the way up)
Volatility: ATR(14) 8.73 (3.0% of price) | annualised 20d 41.5%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.54T
Valuation: trailing P/E 15.04 | forward P/E 18.63 | P/B 5.37 | PEG n/a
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
Price target: mean 391.76 (+36.0% vs last close), range 300.00 - 500.00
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

- [Markets Rise, But HDB Financial Services Ltd Slides to All-Time Low Amid Stock-Specific Sell-Off](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f447b94ac4b725ff9543ecd770&url=https%3a%2f%2fwww.marketsmojo.com%2fnews%2fstocks-in-action%2fhdb-financial-services-ltd-hits-all-time-low-amidst-prolonged-downtrend-4307081&c=4032668756537289188&mkt=en-us)  
  <sub>marketsmojo, 19h ago</sub>  
  Despite a broadly positive market environment, HDB Financial Services Ltd has continued its downward trajectory, hitting a fresh all-time low of Rs.493.8 on 28 ...
- [HDB Financial Services Ltd IPO](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f447b94ac4b725ff9543ecd770&url=https%3a%2f%2fwww.etnownews.com%2fmarkets%2fipo%2fhdb-financial-services-ltd-ipodetail-33990&c=4494909100966851036&mkt=en-us)  
  <sub>ET Now, 13h ago</sub>  
  Find IPO Open Date, Listing Price, Allotment, Live Subscription, Grey Market Premium GMP, Analysis, Review and more. Stay Tuned and apply HDB Financial Services Ltd now.
- [HDFC Bank shares set to end 12-year winning streak in 2026 despite 26% rebound from year's low: What went wrong?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f447b94ac4b725ff9543ecd770&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fhdfc-bank-shares-set-to-end-12-year-winning-streak-in-2026-despite-26-rebound-from-years-low-what-went-wrong%2far-AA2kthih&c=6285962186513888002&mkt=en-us)  
  <sub>Mint on MSN, 13h ago</sub>  
  HDFC Bank shares are poised to break a 12-year run of annual gains, down 13.5% in 2026 despite a November rebound. Leadership uncertainty, governance concerns, and questions about growth and ...
- [HDFC Bank says no cyber attack after merchant services face disruption from third-party provider](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f447b94ac4b725ff9543ecd770&url=https%3a%2f%2fwww.msn.com%2fen-in%2fmoney%2ftopstories%2fhdfc-bank-says-no-cyber-attack-after-merchant-services-face-disruption-from-third-party-provider%2far-AA2krI8p&c=8340107529209511730&mkt=en-us)  
  <sub>Business Today on MSN, 14h ago</sub>  
  The lender also said transactions initiated through static UPI QR codes were continuing to be processed successfully.
- [HDFC Bank merchant app, soundbox services hit by technical glitch; core banking unaffected](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f447b94ac4b725ff9543ecd770&url=https%3a%2f%2fwww.thehansindia.com%2fbusiness%2fhdfc-bank-merchant-app-soundbox-services-hit-by-technical-glitch-core-banking-unaffected-1156798&c=8302651281740874297&mkt=en-us)  
  <sub>The Hans India, 15h ago</sub>  
  The bank said all its core banking services, including NetBanking and Mobile Banking, were functioning normally.
- [HDFC Bank merchant soundboxes affected, core banking services unaffected](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f447b94ac4b725ff9543ecd770&url=https%3a%2f%2fwww.business-standard.com%2findustry%2fbanking%2fhdfc-bank-merchant-services-third-party-disruption-core-banking-unaffected-126122800414_1.html&c=12180960757819192830&mkt=en-us)  
  <sub>Business Standard, 15h ago</sub>  
  HDFC Bank said a disruption at an external software provider affected merchant soundbox alerts and transaction-verification apps, while all core banking services continued normally ...
- [HDFC Bank down 13% YTD, set to snap 12-yr winning run; what does 2027 hold?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f447b94ac4b725ff9543ecd770&url=https%3a%2f%2fwww.business-standard.com%2fmarkets%2fnews%2fhdfc-bank-share-price-down-13-ytd-set-to-snap-12-year-winning-run-what-does-2027-hold-126122800063_1.html&c=8697976162735878582&mkt=en-us)  
  <sub>Business Standard, 15h ago</sub>  
  Analysts are cautiously optimistic about HDFC Bank for 2027, with the focus gradually shifting from post-merger consolidation to sustainable earnings growth and profitability expansion.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.91 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 28.41 (-1.8%), 50d 26.15 (+6.7%), 200d 24.85 (+12.3%); 50d above 200d
Momentum: RSI(14) 52.5 | MACD 0.495 vs signal 0.723 (histogram -0.227)
Returns: 1d -0.9% | 5d -2.5% | 1m -1.6% | 3m +24.5%
52-week range: 21.36 - 36.54 (now 43.1% of the way up)
Volatility: ATR(14) 0.54 (1.9% of price) | annualised 20d 21.0%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 143.61B
Valuation: trailing P/E 18.01 | forward P/E 19.28 | P/B 11.11 | PEG n/a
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
Price target: mean 31.80 (+13.9% vs last close), range 26.20 - 36.00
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

- [JPMorgan Cut Its Walmart (WMT) Stake by 26%: 25.5M Shares](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f122ff4772839a79b86e99abe3&url=https%3a%2f%2ffourweekmba.com%2fjpmorgan-walmart-wmt-stake-13f-2026%2f&c=4636398222477274922&mkt=en-us)  
  <sub>FourWeekMBA, 29h ago</sub>  
  JPMorgan’s list went from 96.3 million to 70.8 million Walmart shares in one summer. At the last close the 25.5 million would be worth $3.2 billion.
- [JPMorgan’s SoFi (SOFI) Stake: 64.1M Shares to Just 0.4M](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f122ff4772839a79b86e99abe3&url=https%3a%2f%2ffourweekmba.com%2fjpmorgan-sofi-stake-13f-2026%2f&c=13338869692793163884&mkt=en-us)  
  <sub>FourWeekMBA, 29h ago</sub>  
  JPMorgan reported about 5% of SoFi at the end of 2025. By September 30, 2026 it listed 431,712 shares. The stock has almost halved since New Year.
- [Cyient DLM investors in a fix: JPMorgan's five concerns post management's revised guidance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f122ff4772839a79b86e99abe3&url=https%3a%2f%2fwww.businesstoday.in%2fmarkets%2fstocks%2fstory%2fcyient-dlm-investors-in-a-fix-jpmorgans-five-concerns-post-managements-revised-guidance-575855-2026-12-28&c=8008057068381580409&mkt=en-us)  
  <sub>Business Today, 14h ago</sub>  
  JPMorgan significantly reduced its financial estimates for the company, citing raw material shortages, supply-chain constraints and a slower-than-expected recovery in revenue realisation.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 310.85 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 309.09 (+0.6%), 50d 323.98 (-4.1%), 200d 326.23 (-4.7%); 50d below 200d
Momentum: RSI(14) 48.0 | MACD -4.830 vs signal -6.733 (histogram 1.903)
Returns: 1d -0.2% | 5d +2.2% | 1m -1.9% | 3m -7.6%
52-week range: 282.84 - 365.18 (now 34.0% of the way up)
Volatility: ATR(14) 6.02 (1.9% of price) | annualised 20d 21.9%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 825.50B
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

### Eli Lilly (LLY) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Eli Lilly is Up 25%, With 25 Buys and 2 Sells, and a $1,530+ Consensus Target](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f5ae9b4bf582923ff8464e7385&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2feli-lilly-25-25-buys-140332585.html&c=11045709134185214670&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Lilly's obesity drugs are growing at a pace that leaves Novo Nordisk and Merck far behind, yet prices are sliding and the valuation sits above nearly every Mag Seven stock. Which force wins out, and ...
- [Weight-loss wars heat up ahead of 2027 — NVO, LLY, GPCR, ABBV and AMGN lead biotech’s year-end watchlist](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f5ae9b4bf582923ff8464e7385&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fweight-loss-wars-heat-up-ahead-of-2027-nvo-lly-gpcr-abbv-and-amgn-lead-biotech-s-year-end-watchlist%2far-AA2ktyuA&c=17185451881009231225&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 9h ago</sub>  
  Novo will cut Wegovy’s list price by about 50% and Ozempic’s by 35%, while Lilly plans price cuts of up to 71% on two diabetes treatments.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,340.21 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 1,366.97 (-2.0%), 50d 1,364.13 (-1.8%), 200d 1,159.86 (+15.5%); 50d above 200d
Momentum: RSI(14) 45.8 | MACD -10.849 vs signal -5.494 (histogram -5.355)
Returns: 1d -0.7% | 5d +1.9% | 1m -3.7% | 3m +13.1%
52-week range: 851.21 - 1,443.50 (now 82.6% of the way up)
Volatility: ATR(14) 30.94 (2.3% of price) | annualised 20d 20.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.19T
Valuation: trailing P/E 43.50 | forward P/E 26.34 | P/B 29.66 | PEG n/a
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
Price target: mean 1,531.43 (+14.3% vs last close), range 960.00 - 1,795.00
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,515.82 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 1,478.88 (+2.5%), 50d 1,549.13 (-2.2%), 200d 1,719.38 (-11.8%); 50d below 200d
Momentum: RSI(14) 53.1 | MACD -7.875 vs signal -24.095 (histogram 16.220)
Returns: 1d -0.9% | 5d +4.1% | 1m +3.3% | 3m -11.5%
52-week range: 1,355.00 - 2,295.00 (now 17.1% of the way up)
Volatility: ATR(14) 46.46 (3.1% of price) | annualised 20d 25.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 76.85B
Valuation: trailing P/E 40.00 | forward P/E 28.80 | P/B 9.37 | PEG n/a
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
Price target: mean 2,129.68 (+40.5% vs last close), range 1,600.00 - 2,700.00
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

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming MELI)

### Microsoft (MSFT) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Microsoft CEO Satya Nadella Questions Whether AI Is Actually Making People’s Lives Better – Warns ‘Golden Ages’ Need Agency](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ecea72402ca16674430039ac8b&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fmicrosoft-satya-nadella-ai-golden-age-human-impact-david-mona-lisa%2fcNdMe99RaBy&c=1237781632485457908&mkt=en-us)  
  <sub>Stocktwits, 19h ago</sub>  
  CEO Satya Nadella believes creating AI breakthroughs that future generations may celebrate is not enough to make this a golden age. Drawing a parallel with Renaissance masterpieces such as Michelangel ...
- [Microsoft CEO Satya Nadella Wants an Emergency Brake on AI Agents](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ecea72402ca16674430039ac8b&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2fai%2farticles%2fmicrosoft-ceo-satya-nadella-wants-132240346.html&c=1254240208413344603&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Satya Nadella wants every AI agent treated like an insider risk, complete with a kill switch. The twist is that Microsoft already sells the controls he describes, while it pours billions into the very ...
- [US Strike On Cuba Weighs On Stocks — NVDA, SMCI, MSFT, SKHY In Focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ecea72402ca16674430039ac8b&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fus-strike-cuba-weighs-on-stocks-nvda-smci-msft-skhy-focus%2fcNdMk7bRa98&c=16326542537114219202&mkt=en-us)  
  <sub>Stocktwits, 11h ago</sub>  
  Oil prices recovered from early losses and traded higher on Monday amid developments in U.S.-Iran diplomatic efforts.
- [Microsoft says an attacker spent about $30 on AI compute to target 25 financial firms](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ecea72402ca16674430039ac8b&url=https%3a%2f%2fcryptobriefing.com%2fmicrosoft-ai-attack-30-dollars-financial-firms%2f&c=2066803793859255774&mkt=en-us)  
  <sub>Crypto Briefing, 30h ago</sub>  
  Microsoft found hackers used just $30 of AI compute to launch 17,000 attacks against 25 financial firms in under five days.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 462.79 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 455.13 (+1.7%), 50d 494.12 (-6.3%), 200d 450.78 (+2.7%); 50d above 200d
Momentum: RSI(14) 48.0 | MACD -9.983 vs signal -14.766 (histogram 4.783)
Returns: 1d -0.8% | 5d +2.4% | 1m -5.5% | 3m -9.1%
52-week range: 352.83 - 555.80 (now 54.2% of the way up)
Volatility: ATR(14) 12.94 (2.8% of price) | annualised 20d 38.1%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.44T
Valuation: trailing P/E 24.15 | forward P/E 19.10 | P/B 7.31 | PEG n/a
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

- [Stock market today: Dow falls after Trump's 'precision strike' on Cuba; Nvidia shares tumble (live coverage)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ed61f94f0387e2e3693f38150b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fstock-market-today-dow-falls-after-trumps-precision-strike-on-cuba-nvidia-shares-tumble-live-coverage%2far-AA2ktydb&c=3160666831640073435&mkt=en-us)  
  <sub>Investor's Business Daily on MSN, 9h ago</sub>  
  The Dow Jones index drops Monday on President Trump's "precision strike" on Cuba. Nvidia stock sells off.
- [One Nvidia Supplier Just Made a Move That Could Boost NVDA Stock in 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ed61f94f0387e2e3693f38150b&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fone-nvidia-supplier-just-made-233000197.html&c=13837801068455897101&mkt=en-us)  
  <sub>Yahoo Finance, 23h ago</sub>  
  Nvidia stock (NVDA) could gain if smaller SK hynix memory stacks help it ship more AI chips. Here is the catch.
- [Nvidia stock price in 2030: What a $1,000 investment could be worth](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ed61f94f0387e2e3693f38150b&url=https%3a%2f%2ffinance.yahoo.com%2fpersonal-finance%2finvesting%2farticle%2fnvidia-stock-price-in-2030-what-a-1000-investment-could-be-worth-141703755.html&c=6137538157776345367&mkt=en-us)  
  <sub>Yahoo Finance, 8h ago</sub>  
  What could $1,000 in Nvidia be worth in 2030? One analyst's scenarios range from about $280 to $3,200. See the assumptions behind the range and five swing factors to watch.
- [NVDA, INTC, MU re-rating coming? World Trade Securities sees chip recovery in 2027 as earnings, backlog signal expansion despite stock correction](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ed61f94f0387e2e3693f38150b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fnvda-intc-mu-re-rating-coming-world-trade-securities-sees-chip-recovery-in-2027-as-earnings-backlog-signal-expansion-despite-stock-correction%2far-AA2ks4ux&c=4948446848932397769&mkt=en-us)  
  <sub>Stocktwits on MSN, 18h ago</sub>  
  WTS forecast DRAM demand to grow about 40% in 2027, while supply growth is just 19%. ・Spending on wafer fabrication equipment will rise 42% to around $220 billion next year, and roughly $255 billion ...
- [US Strike On Cuba Weighs On Stocks — NVDA, SMCI, MSFT, SKHY In Focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ed61f94f0387e2e3693f38150b&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fus-strike-cuba-weighs-on-stocks-nvda-smci-msft-skhy-focus%2fcNdMk7bRa98&c=16326542537114219202&mkt=en-us)  
  <sub>Stocktwits, 11h ago</sub>  
  Oil prices recovered from early losses and traded higher on Monday amid developments in U.S.-Iran diplomatic efforts.
- [Stocks to Watch: Nvidia, Strategy, Carnival](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ed61f94f0387e2e3693f38150b&url=https%3a%2f%2fwww.wsj.com%2flivecoverage%2fstock-market-today-dow-sp-500-nasdaq-12-28-2026%2fcard%2fs6abES05BE7cW7Y8MzbL&c=13274673640497222895&mkt=en-us)  
  <sub>The Wall Street Journal, 23h ago</sub>  
  The AI chip maker fell 3% in premarket trading after President Trump said he wouldn’t veto a bipartisan bill to toughen chip-export controls to China, even as he complained that it was “bad and ...
- [AI predicts date when Nvidia stock will reclaim $5 trillion](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ed61f94f0387e2e3693f38150b&url=https%3a%2f%2ffinbold.com%2fai-predicts-date-when-nvidia-stock-will-reclaim-5-trillion%2f&c=5751264414576589372&mkt=en-us)  
  <sub>Finbold, 9h ago</sub>  
  Nvidia took less than three months to lose $2 trillion in market capitalization and ChatGPT estimates that the way back up will be longer.
- [What Singapore Charging Megaspeed Over $162 Million in Diverted Nvidia Chips Means for Investors](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ed61f94f0387e2e3693f38150b&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f28%2fwhat-singapore-charging-megaspeed-over-162-million-in-diverted-nvidia-chips-means-for-investors%2f&c=14831252876976545963&mkt=en-us)  
  <sub>24/7 Wall St., 11h ago</sub>  
  Singapore's case over diverted servers never accuses Nvidia of anything. What's making this scandal hard for shareholders to shrug off?
- [Nvidia (NVDA) CFO Gets $35M of Stay-Put Stock: $47,880 a Day](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ed61f94f0387e2e3693f38150b&url=https%3a%2f%2ffourweekmba.com%2fnvidia-nvda-cfo-kress-retention-stock-35-million-per-day%2f&c=14067159742242959838&mkt=en-us)  
  <sub>FourWeekMBA, 30h ago</sub>  
  Nvidia’s 8-K gives CFO Colette Kress $35M in stock that vests over two years if she stays. Our sum: $47,880 for each of the 731 days. Others get $15M.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 138.96 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 137.00 (+1.4%), 50d 165.64 (-16.1%), 200d 197.85 (-29.8%); 50d below 200d
Momentum: RSI(14) 45.6 | MACD -6.941 vs signal -10.297 (histogram 3.356)
Returns: 1d -2.0% | 5d -1.6% | 1m -6.9% | 3m -39.3%
52-week range: 119.22 - 239.24 (now 16.4% of the way up)
Volatility: ATR(14) 8.27 (6.0% of price) | annualised 20d 70.3%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.34T
Valuation: trailing P/E 14.93 | forward P/E 8.35 | P/B 12.54 | PEG n/a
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
Price target: mean 233.39 (+68.0% vs last close), range 135.00 - 360.00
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

- [Weight-loss wars heat up ahead of 2027 — NVO, LLY, GPCR, ABBV and AMGN lead biotech’s year-end watchlist](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f784a840a29837d21d79847619&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fweight-loss-wars-heat-up-ahead-of-2027-nvo-lly-gpcr-abbv-and-amgn-lead-biotech-s-year-end-watchlist%2far-AA2ktyuA&c=17185451881009231225&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 9h ago</sub>  
  Novo will cut Wegovy’s list price by about 50% and Ozempic’s by 35%, while Lilly plans price cuts of up to 71% on two diabetes treatments.
- [Eli Lilly is Up 25%, With 25 Buys and 2 Sells, and a $1,530+ Consensus Target](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f784a840a29837d21d79847619&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2feli-lilly-25-25-buys-140332585.html&c=11045709134185214670&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Lilly's obesity drugs are growing at a pace that leaves Novo Nordisk and Merck far behind, yet prices are sliding and the valuation sits above nearly every Mag Seven stock. Which force wins out, and ...
- [Novo Nordisk's next big catalyst arrives in January (hint: it's a weight-loss drug)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f784a840a29837d21d79847619&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fnovo-nordisks-next-big-catalyst-arrives-in-january-hint-its-a-weight-loss-drug%2far-AA2kqoQH&c=16142908618005846078&mkt=en-us)  
  <sub>The Motley Fool on MSN, 30h ago</sub>  
  Novo Nordisk's follow-up to Wegovy, a weight-loss drug, is about to hit the market.
- [Social Security Retirees Get a Bigger Check in 2027. These 3 Healthcare Dividend Stocks Can Raise Your Income Even More](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f784a840a29837d21d79847619&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fother%2fsocial-security-retirees-get-a-bigger-check-in-2027-these-3-healthcare-dividend-stocks-can-raise-your-income-even-more%2far-AA2krBlU&c=5800723764554171763&mkt=en-us)  
  <sub>The Motley Fool on MSN, 22h ago</sub>  
  Social Security checks are going to rise, on average, by $75 in 2027, but high-yield stocks like Medtronic, Novo Nordisk, and Pfizer can add even more to the kitty.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.06 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 40.20 (-0.3%), 50d 40.04 (+0.0%), 200d 42.58 (-5.9%); 50d below 200d
Momentum: RSI(14) 50.8 | MACD -0.285 vs signal -0.214 (histogram -0.070)
Returns: 1d +1.1% | 5d +4.1% | 1m -2.2% | 3m +3.5%
52-week range: 35.29 - 63.98 (now 16.6% of the way up)
Volatility: ATR(14) 0.92 (2.3% of price) | annualised 20d 25.8%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 176.36B
Valuation: trailing P/E 10.14 | forward P/E 11.40 | P/B 5.40 | PEG n/a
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
Price target: mean 44.94 (+12.2% vs last close), range 38.31 - 62.25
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

- [What Is Drawing Fresh Attention To Procter & Gamble (PG)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ff99584fa696b14f013a9a4660&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fdrawing-fresh-attention-procter-gamble-231126594.html&c=18300617068137863684&mkt=en-us)  
  <sub>Yahoo Finance, 24h ago</sub>  
  Procter & Gamble (PG) is back in focus after Bank of America flagged the consumer products giant as one of its preferred U.S. staples picks for 2027, spotlighting hair care, personal care, and baby ...
- [Is Procter & Gamble Stock a Buy Before 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274ff99584fa696b14f013a9a4660&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fis-procter-gamble-stock-a-buy-before-2027%2far-AA2kqfs8&c=903289132328440271&mkt=en-us)  
  <sub>The Motley Fool on MSN, 25h ago</sub>  
  Procter & Gamble is a firm hold, but that may not be enough to attract buyers.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 176.09 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 174.29 (+1.0%), 50d 169.07 (+4.2%), 200d 152.02 (+15.8%); 50d above 200d
Momentum: RSI(14) 61.7 | MACD 1.729 vs signal 1.940 (histogram -0.212)
Returns: 1d -0.2% | 5d +1.0% | 1m +1.7% | 3m +18.2%
52-week range: 138.04 - 177.08 (now 97.5% of the way up)
Volatility: ATR(14) 2.44 (1.4% of price) | annualised 20d 11.5%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 408.14B
Valuation: trailing P/E 26.52 | forward P/E 23.67 | P/B 7.51 | PEG n/a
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
Price target: mean 181.39 (+3.0% vs last close), range 151.00 - 205.00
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 183.42 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 183.38 (+0.0%), 50d 192.73 (-4.8%), 200d 193.41 (-5.2%); 50d below 200d
Momentum: RSI(14) 44.9 | MACD -3.083 vs signal -3.848 (histogram 0.765)
Returns: 1d +0.1% | 5d +2.6% | 1m -3.2% | 3m -8.7%
52-week range: 157.85 - 217.87 (now 42.6% of the way up)
Volatility: ATR(14) 2.90 (1.6% of price) | annualised 20d 18.9%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 252.37B
Valuation: trailing P/E 16.03 | forward P/E 13.17 | P/B 2.66 | PEG n/a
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
Price target: mean 201.73 (+10.0% vs last close), range 181.20 - 221.98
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

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 9 headline(s), none naming RY)

### Teva Pharmaceutical (TEVA) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [TEVA Rejected at $43.89 Resistance, $40.30 Support Next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f921aa4440a8bce0b894ec2612&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f1%2fPrice-Driven_Insight_from_TEVA_for_Rule-Based_Strategy_122726114802_1798433283.html&c=2035984684288047606&mkt=en-us)  
  <sub>Stock Traders Daily, 18h ago</sub>  
  TEVA was rejected at long-term resistance of $43.89 on Dec 18 and is moving toward support at $40.30. Mixed signals across timeframes. Dec 24 analysis.
- [Teva- Pharmaceutical Industries Ltd](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274f921aa4440a8bce0b894ec2612&url=https%3a%2f%2f247wallst.com%2fcompanies%2fteva%2fprice-prediction%2f&c=794072516609112509&mkt=en-us)  
  <sub>24/7 Wall St, 24h ago</sub>  
  Looking ahead to 2030, our model projects TEVA could trade at an average price of $73.11, with a potential range between $54.83 and $91.39. This represents a potential 79.1% return from today’s price.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.38 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 39.45 (+2.4%), 50d 40.55 (-0.4%), 200d 36.01 (+12.1%); 50d above 200d
Momentum: RSI(14) 53.1 | MACD 0.006 vs signal -0.272 (histogram 0.278)
Returns: 1d -1.1% | 5d +1.4% | 1m +1.3% | 3m +3.9%
52-week range: 28.35 - 44.50 (now 74.5% of the way up)
Volatility: ATR(14) 1.17 (2.9% of price) | annualised 20d 29.1%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 47.12B
Valuation: trailing P/E 91.77 | forward P/E 12.92 | P/B 5.91 | PEG n/a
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
Price target: mean 50.54 (+25.2% vs last close), range 42.12 - 57.00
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

- [Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274fcab9344179449df2b9bba32ad&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2ftm-stock&c=6334363446814354662&mkt=en-us)  
  <sub>Business Insider, 11h ago</sub>  
  Latest quote: 224.84 +3.41 (+1.54%) No data available Try again later Founded in 1937, Toyota is one of the world's largest automakers, with 11.3 million units sold at retail in fiscal 2026, including ...
- [Trump's Canada auto tariffs could double to 50% from January 1 as US trade talks remain uncertain](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274fcab9344179449df2b9bba32ad&url=https%3a%2f%2fwww.hindustantimes.com%2fworld-news%2fus-news%2ftrumps-canada-auto-tariffs-could-double-to-50-from-january-1-as-us-trade-talks-remain-uncertain-101798466880174.html&c=14959561614087746874&mkt=en-us)  
  <sub>Hindustan Times, 8h ago</sub>  
  Trump's Canada auto tariffs could rise to 50% from January 1 as trade talks continue, raising concerns among Honda, Toyota and North American automakers.
- [Toyota Motor Corporation](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274fcab9344179449df2b9bba32ad&url=https%3a%2f%2f247wallst.com%2fcompanies%2ftm%2fprice-prediction%2f&c=4569927733816091165&mkt=en-us)  
  <sub>24/7 Wall St, 25h ago</sub>  
  Looking ahead to 2030, our model projects TM could trade at an average price of $417.41, with a potential range between $313.05 and $521.76. This represents a potential 88.5% return from today’s price ...
- [Americans are embracing a cheaper new way to beat gas prices](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3274fcab9344179449df2b9bba32ad&url=https%3a%2f%2fwww.thestreet.com%2fautomotive%2famericans-embracing-hybrid-vehicles-cheaper-new-way-to-beat-gas-prices&c=7473865681015470081&mkt=en-us)  
  <sub>TheStreet, 21h ago</sub>  
  Hybrid cars and SUVs are selling faster. Gas prices explain part of it, and Toyota’s lots explain the rest. Every few years, American drivers rediscover the same lesson. When gas gets expensive, the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 218.10 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 212.56 (+2.6%), 50d 208.14 (+4.8%), 200d 194.56 (+12.1%); 50d above 200d
Momentum: RSI(14) 58.0 | MACD 2.732 vs signal 1.786 (histogram 0.946)
Returns: 1d -1.5% | 5d +5.7% | 1m +1.1% | 3m +15.8%
52-week range: 166.50 - 248.29 (now 63.1% of the way up)
Volatility: ATR(14) 4.33 (2.0% of price) | annualised 20d 29.9%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 255.89B
Valuation: trailing P/E 9.95 | forward P/E 13.82 | P/B 17.36 | PEG n/a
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
Price target: mean 238.08 (+9.2% vs last close), range 230.00 - 253.00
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

- [ExxonMobil Stock Into 2027: Can XOM Grow if Brent Falls to $85?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32750066f944469dfbca56dcce891c&url=https%3a%2f%2fwww.tradingkey.com%2fanalysis%2fstocks%2fus-stocks%2f262362961-exxonmobil-stock-into-2027-xom-brent-85-forecast-65-oil-plan-5-million-barrels-20-billion-buyback-161-69-fibonacci-166-03-december-high-december-28-2026-tradingkey&c=8405511393429272286&mkt=en-us)  
  <sub>tradingkey, 10h ago</sub>  
  TradingKey - ExxonMobil stock is up 33% in 2026 with Brent near $90. Forecasters see $85 in 2027, but Exxon's plan is built on $65. XOM levels to watch.
- [Exxon Mobil (XOM) share price](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32750066f944469dfbca56dcce891c&url=https%3a%2f%2feconomictimes.indiatimes.com%2fmarkets%2fus-stocks%2fexxonmobil-holdings-corporation%2fxom&c=7725295780730614059&mkt=en-us)  
  <sub>The Economic Times, 9h ago</sub>  
  Exxon Mobil Corporation, stylized as ExxonMobil, is an American multinational oil and gas corporation headquartered in Irving, Texas. It is the largest direct descendant of John D. Rockefeller's ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 160.82 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 157.80 (+1.9%), 50d 165.77 (-3.0%), 200d 157.73 (+2.0%); 50d above 200d
Momentum: RSI(14) 53.1 | MACD -1.708 vs signal -2.866 (histogram 1.158)
Returns: 1d +0.4% | 5d +4.2% | 1m +1.7% | 3m -1.0%
52-week range: 118.49 - 187.25 (now 61.6% of the way up)
Volatility: ATR(14) 3.20 (2.0% of price) | annualised 20d 28.2%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 656.02B
Valuation: trailing P/E 16.55 | forward P/E 13.20 | P/B 2.47 | PEG n/a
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
Price target: mean 183.57 (+14.1% vs last close), range 162.00 - 213.00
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.50 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 26.14 (-2.5%), 50d 26.56 (-4.0%), 200d 27.42 (-7.0%); 50d below 200d
Momentum: RSI(14) 34.7 | MACD -0.259 vs signal -0.230 (histogram -0.029)
Returns: 1d -1.1% | 5d -2.8% | 1m -3.2% | 3m -9.7%
52-week range: 25.49 - 29.49 (now 0.3% of the way up)
Volatility: ATR(14) 0.26 (1.0% of price) | annualised 20d 11.6%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 27.60M | fund size: 703.80M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming DBA)

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [4 Commodity ETFs that Thumped the S&P 500 in 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327522482d4cb9bafa8535ef707d12&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2f4-commodity-etfs-thumped-p-130000701.html&c=6341185226616646164&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Commodity ETFs delivered mixed performances in 2026, with some emerging as standout winners despite broader market uncertainties.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.11 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 29.09 (-3.4%), 50d 30.64 (-8.2%), 200d 30.19 (-6.9%); 50d above 200d
Momentum: RSI(14) 32.9 | MACD -0.584 vs signal -0.588 (histogram 0.004)
Returns: 1d -0.7% | 5d -3.6% | 1m -4.0% | 3m -13.5%
52-week range: 22.36 - 34.10 (now 49.0% of the way up)
Volatility: ATR(14) 0.41 (1.5% of price) | annualised 20d 18.3%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 111.40M | fund size: 3.13B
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.92 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 90.02 (-0.1%), 50d 90.86 (-1.0%), 200d 93.77 (-4.1%); 50d below 200d
Momentum: RSI(14) 42.9 | MACD -0.272 vs signal -0.316 (histogram 0.044)
Returns: 1d -0.0% | 5d +0.2% | 1m -0.9% | 3m -1.6%
52-week range: 89.69 - 97.74 (now 2.9% of the way up)
Volatility: ATR(14) 0.33 (0.4% of price) | annualised 20d 4.7%
Volume: 0.01x the 20-day average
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
Share count change: 1 week: +0.3% (42.63M) over 7d | 1 month: -0.2% (-30.07M) over 30d | 3 months: -6.7% (-960.46M) over 90d
Shares outstanding: 149.73M | fund size: 13.46B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 4 headline(s), none naming EMB)

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ High Yield Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32751ed71e4818a6a2a73dac6c28d7&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-high-yield-corporate-bond-etf-us4642885135&c=11187015671166576047&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live iShares iBoxx $ High Yield Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.33 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 76.22 (+0.2%), 50d 76.68 (-0.5%), 200d 78.72 (-3.0%); 50d below 200d
Momentum: RSI(14) 48.8 | MACD -0.131 vs signal -0.189 (histogram 0.058)
Returns: 1d -0.0% | 5d +0.4% | 1m -0.2% | 3m -1.6%
52-week range: 75.95 - 81.18 (now 7.4% of the way up)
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 195.60M | fund size: 14.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [IEF - iShares 7-10 Year Treasury Bond ETF Momentum Grade & Price Performance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32751709c04d0a85fe7801f9b62042&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fIEF%2fmomentum%2fperformance&c=13297058771544678339&mkt=en-us)  
  <sub>Seeking Alpha, 23h ago</sub>  
  iShares 7-10 Year Treasury Bond ETF (IEF) stock price is 90.84 and iShares 7-10 Year Treasury Bond ETF (IEF) 10-day simple moving average is 91.28. iShares 7-10 Year Treasury Bond ETF (IEF) stock ...
- [Robin Brooks sees limited Treasury yield upside from Fed pivot, Schwab’s Colin Martin favors bonds in 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32751709c04d0a85fe7801f9b62042&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2frobin-brooks-sees-limited-treasury-yield-upside-from-fed-pivot-schwab-s-colin-martin-favors-bonds-in-2027%2far-AA2krSkf&c=17531635562350362950&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 16h ago</sub>  
  Robin Brooks cited easing oil prices, restored credibility of the Fed Chair Kevin Warsh, and France’s debt crisis as factors reducing the risk of a spike in long-term U.S. Treasury yields following a ...
- [AGG's First Losing Year Since 2022 Is the Smallest of Its Four, and Not the Warning It Looks Like](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32751709c04d0a85fe7801f9b62042&url=https%3a%2f%2fwww.ainvest.com%2fnews%2faggs-first-losing-year-since-2022-is-the-smallest-of-its-four-and-not-the-warning-it-looks-like-2612%2f&c=17323230785191806533&mkt=en-us)  
  <sub>ainvest, 31h ago</sub>  
  iShares Core U.S. Aggregate Bond ETF (AGG) was down 0.5% in 2026, its fourth losing year and smallest of four. The loss followed Fed hikes to 4.00%-4.25% and a 10-year Treasury yield rise to 5.04%, ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.85 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 91.10 (-0.3%), 50d 91.09 (-0.3%), 200d 92.83 (-2.1%); 50d below 200d
Momentum: RSI(14) 45.9 | MACD -0.058 vs signal 0.034 (histogram -0.092)
Returns: 1d +0.1% | 5d -0.1% | 1m -1.3% | 3m +1.5%
52-week range: 88.92 - 97.99 (now 21.2% of the way up)
Volatility: ATR(14) 0.38 (0.4% of price) | annualised 20d 6.3%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 146.00M | fund size: 13.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should Vanguard Russell 2000 Index Fund ETF shares (VTWO) be on your investing radar?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275090f174c64a312e029f12b7477&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fshould-vanguard-russell-2000-index-fund-etf-shares-vtwo-be-on-your-investing-radar%2far-AA2ktdFx&c=9691117640376976758&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  If you're interested in broad exposure to the Small Cap Blend segment of the US equity market, look no further than the Vanguard Russell 2000 Index Fund ETF Shares (VTWO), a passively managed exchange ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 267.29 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 268.17 (-0.3%), 50d 272.20 (-1.8%), 200d 280.48 (-4.7%); 50d below 200d
Momentum: RSI(14) 48.2 | MACD -1.835 vs signal -2.430 (histogram 0.594)
Returns: 1d -0.3% | 5d +0.2% | 1m -0.6% | 3m -4.5%
52-week range: 239.61 - 305.09 (now 42.3% of the way up)
Volatility: ATR(14) 4.15 (1.6% of price) | annualised 20d 18.3%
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
Shares outstanding: 281.05M | fund size: 75.12B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ Investment Grade Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32751d76014d218fbb1fbb3a4f6ed1&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-investment-grade-corporate-bond-etf-us4642872422&c=7135113393734162226&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live iShares iBoxx $ Investment Grade Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.11 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 103.35 (-0.2%), 50d 103.59 (-0.5%), 200d 106.27 (-3.0%); 50d below 200d
Momentum: RSI(14) 44.4 | MACD -0.133 vs signal -0.078 (histogram -0.055)
Returns: 1d +0.1% | 5d -0.1% | 1m -1.1% | 3m +0.6%
52-week range: 101.83 - 111.72 (now 12.9% of the way up)
Volatility: ATR(14) 0.40 (0.4% of price) | annualised 20d 4.8%
Volume: 0.05x the 20-day average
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 293.50M | fund size: 30.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [An equal-weight ETF could hedge mega-cap risk when investing in the S&P 500 index (GSPC). Here's the catch.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32750260ec4b8f829c22bb3ab92ddf&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fan-equal-weight-etf-could-hedge-mega-cap-risk-when-investing-in-the-s-p-500-index-gspc-here-s-the-catch%2far-AA2ks6uE&c=6507713663983869065&mkt=en-us)  
  <sub>The Motley Fool on MSN, 19h ago</sub>  
  Typical S&P 500 index funds will spread your dollars across 500 companies -- but far from evenly, which is problematic.
- [The Rotation Is Real. The Money Went Somewhere Else.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32750260ec4b8f829c22bb3ab92ddf&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-rotation-is-real-the-money-went-somewhere-else-2612%2f&c=14629184078766627783&mkt=en-us)  
  <sub>ainvest, 10h ago</sub>  
  HTX Research's Dec. 28 report puts the S&P 500 up 1.78% to 7,430.93 for the four sessions to Dec. 24, with a real rotation begun around October.
- [The Week Ahead – Santa’s Window Is Open, Will the Next Buyers Please Step Up?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32750260ec4b8f829c22bb3ab92ddf&url=https%3a%2f%2fpro.thestreet.com%2fmarket-commentary%2fthe-week-ahead-santas-window-is-open-will-the-next-buyers-please-step-up&c=8168092881884123601&mkt=en-us)  
  <sub>TheStreet Pro, 26h ago</sub>  
  Systematic buying helped power broad gains across the S&P 500 and a second straight weekly advance. The question for the last four sessions of 2026 is whether the next set of buyers picks up the baton ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 217.26 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 215.42 (+0.9%), 50d 216.51 (+0.3%), 200d 210.87 (+3.0%); 50d above 200d
Momentum: RSI(14) 54.6 | MACD -0.170 vs signal -0.697 (histogram 0.527)
Returns: 1d -0.3% | 5d +1.0% | 1m +0.7% | 3m +3.6%
52-week range: 188.07 - 223.33 (now 82.8% of the way up)
Volatility: ATR(14) 2.72 (1.3% of price) | annualised 20d 15.3%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 155.55M | fund size: 33.80B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares 1-3 Year Treasury Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32751477524530923e335640509aeb&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-1-3-year-treasury-bond-etf-us4642874576&c=10462755531876775137&mkt=en-us)  
  <sub>Business Insider, 8h ago</sub>  
  Latest quote: 81.14 +0.01 (+0.01%) No data available Try again later Snapshot Updated Dec 28, 2026 09:21:01 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.15 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 81.25 (-0.1%), 50d 81.37 (-0.3%), 200d 81.81 (-0.8%); 50d below 200d
Momentum: RSI(14) 42.7 | MACD -0.068 vs signal -0.046 (histogram -0.023)
Returns: 1d +0.0% | 5d +0.0% | 1m -0.6% | 3m +0.0%
52-week range: 81.05 - 83.18 (now 4.7% of the way up)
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 209.30M | fund size: 16.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR Portfolio TIPS Index ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32751b80be4fb79fbeabdcdd0f66db&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-spdr-portfolio-tips-index-etf-us78464a6560&c=8679476136650955556&mkt=en-us)  
  <sub>Business Insider, 20h ago</sub>  
  Latest quote: 24.40 +0.07 (+0.29%) No data available Try again later Snapshot Updated Dec 28, 2026 04:00:01 AM ET Historical Prices No data available Try again later ...
- [Schwab U.S. TIPS ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32751b80be4fb79fbeabdcdd0f66db&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fschwab-us-tips-etf-us8085248701&c=10837433310055439896&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live Schwab U.S. TIPS ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Top 3 New Year's Resolutions for Investors in 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32751b80be4fb79fbeabdcdd0f66db&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2ftop-3-new-years-resolutions-for-investors-in-2027%2far-AA2krtlt&c=8625725359889046672&mkt=en-us)  
  <sub>The Motley Fool on MSN, 24h ago</sub>  
  Want to have a more calm, confident, peaceful year of investing in 2027? These three tips could help.
- [Nippon India Nifty India Defence ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32751b80be4fb79fbeabdcdd0f66db&url=https%3a%2f%2fwww.etnownews.com%2fstocks%2fnippon-i-nifty-india-defence-etf-defencbees-share-price-stockdetail-98227&c=10329240811588678129&mkt=en-us)  
  <sub>ET Now, 16h ago</sub>  
  Get the latest Nippon I Nifty India Defence ETF Share Price with live NSE & BSE updates, Nippon I Nifty India Defence ETF stock charts, history, technicals, analyst ratings, buy/sell tips, financial ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.23 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 104.51 (-0.3%), 50d 105.23 (-0.9%), 200d 107.71 (-3.2%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -0.260 vs signal -0.230 (histogram -0.030)
Returns: 1d +0.1% | 5d +0.0% | 1m -1.5% | 3m +0.1%
52-week range: 103.90 - 111.88 (now 4.2% of the way up)
Volatility: ATR(14) 0.32 (0.3% of price) | annualised 20d 5.5%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 177.70M | fund size: 18.52B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Robin Brooks sees limited Treasury yield upside from Fed pivot, Schwab’s Colin Martin favors bonds in 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275196a3b4d97b41ff863cb416762&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2frobin-brooks-sees-limited-treasury-yield-upside-from-fed-pivot-schwab-s-colin-martin-favors-bonds-in-2027%2far-AA2kswwp&c=12732395301562859889&mkt=en-us)  
  <sub>Stocktwits on MSN, 16h ago</sub>  
  However, he noted that a Fed pivot is not “imminent,” with the consensus being three 25-basis-point hikes in the first half of next year. ・This would likely create a scenario for a continued strong ...
- [The 10-Year Is Back Above 5%. The Slice of History That Matches Is a Coin Flip.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275196a3b4d97b41ff863cb416762&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-10-year-is-back-above-5-percent-the-slice-of-history-that-matches-is-a-coin-flip-2612%2f&c=17779762086443644564&mkt=en-us)  
  <sub>ainvest, 16h ago</sub>  
  The 10-year Treasury note was yielding 5.04% at its latest close on Dec 24, which puts it on track to start 2027 at 5% or higher for the first time since 2002. The historical record for those openings ...
- [Trump Wants the World's Lowest Rate. The 10-Year Sets the Bill.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275196a3b4d97b41ff863cb416762&url=https%3a%2f%2fwww.ainvest.com%2fnews%2ftrump-wants-the-worlds-lowest-rate-the-10-year-sets-the-bill-2612%2f&c=773844750651897354&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  President Trump demanded the world's lowest interest rate, but the 10-year Treasury, not the Fed, sets the government's borrowing bill.
- [Bonds out-yield stocks by the most in over 20 years](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275196a3b4d97b41ff863cb416762&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686808-bonds-out-yield-stocks-by-the-most-in-over-20-years&c=16988424186421210858&mkt=en-us)  
  <sub>Seeking Alpha, 12h ago</sub>  
  The 10-year Treasury yield was about 5.03%, nearly 4 points above the S&P 500's 1.06% dividend yield, widest in over 20 years, Zaccardi says.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 79.86 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 80.67 (-1.0%), 50d 80.86 (-1.2%), 200d 83.14 (-4.0%); 50d below 200d
Momentum: RSI(14) 42.1 | MACD -0.228 vs signal -0.040 (histogram -0.188)
Returns: 1d +0.2% | 5d -0.6% | 1m -2.9% | 3m +1.6%
52-week range: 77.11 - 90.82 (now 20.0% of the way up)
Volatility: ATR(14) 0.63 (0.8% of price) | annualised 20d 11.0%
Volume: 0.04x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 109.70M | fund size: 8.76B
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.77 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 30.02 (-0.8%), 50d 29.55 (+0.8%), 200d 28.43 (+4.7%); 50d above 200d
Momentum: RSI(14) 47.9 | MACD 0.072 vs signal 0.165 (histogram -0.093)
Returns: 1d +0.3% | 5d -2.3% | 1m +0.6% | 3m +3.7%
52-week range: 26.47 - 30.50 (now 82.0% of the way up)
Volatility: ATR(14) 0.17 (0.6% of price) | annualised 20d 11.7%
Volume: 0.10x the 20-day average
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
Share count change: 1 week: +2.6% (12.27M) over 7d | 1 month: +1.1% (5.19M) over 30d | 3 months: +56.7% (175.93M) over 90d
Shares outstanding: 16.34M | fund size: 486.48M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming UUP)

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Europe's 11% Gain Shrinks to About 1% in Dollars Before Dividends](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32750c89d84454a16c2dee03f553f2&url=https%3a%2f%2fwww.ainvest.com%2fnews%2feuropes-11-percent-gain-shrinks-to-about-1-percent-in-dollars-before-dividends-2612%2f&c=706590282707564068&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  Europe's STOXX 600 gained 11.22% in euros this year through Dec. 24, but the euro's 9.12% drop against the dollar cut the local gain to about 1.1% ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 84.98 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 84.81 (+0.2%), 50d 86.22 (-1.4%), 200d 87.55 (-2.9%); 50d below 200d
Momentum: RSI(14) 49.8 | MACD -0.549 vs signal -0.758 (histogram 0.208)
Returns: 1d -0.7% | 5d +2.9% | 1m +0.0% | 3m -3.8%
52-week range: 79.18 - 93.19 (now 41.4% of the way up)
Volatility: ATR(14) 1.01 (1.2% of price) | annualised 20d 16.5%
Volume: 0.02x the 20-day average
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
Weighted price target: +23.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 282.09M | fund size: 23.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard FTSE Emerging Markets ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327510742b470997dfe94bd159bb50&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvanguard-ftse-emerging-markets-index-fund-etf-shares-us9220428588&c=16767634429554103983&mkt=en-us)  
  <sub>Insider, 8h ago</sub>  
  Live Vanguard FTSE Emerging Markets ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.92 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 53.38 (-2.7%), 50d 54.71 (-5.1%), 200d 57.77 (-10.1%); 50d below 200d
Momentum: RSI(14) 40.6 | MACD -0.724 vs signal -0.726 (histogram 0.002)
Returns: 1d -1.2% | 5d -1.4% | 1m -1.6% | 3m -13.0%
52-week range: 50.62 - 61.44 (now 12.0% of the way up)
Volatility: ATR(14) 0.90 (1.7% of price) | annualised 20d 21.7%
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
Weighted price target: +64.4% above the current prices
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
Shares outstanding: 1.42B | fund size: 73.62B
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.29 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 70.67 (+3.7%), 50d 74.18 (-1.2%), 200d 87.72 (-16.5%); 50d below 200d
Momentum: RSI(14) 55.7 | MACD 0.096 vs signal -0.785 (histogram 0.881)
Returns: 1d -0.8% | 5d +1.7% | 1m +8.6% | 3m -15.3%
52-week range: 64.56 - 102.94 (now 22.7% of the way up)
Volatility: ATR(14) 1.64 (2.2% of price) | annualised 20d 18.5%
Volume: 0.10x the 20-day average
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
Weighted price target: +54.3% above the current prices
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
Share count change: 1 week: -5.8% (-31.98M) over 7d | 1 month: -22.7% (-152.93M) over 30d | 3 months: -20.4% (-133.49M) over 90d
Shares outstanding: 7.11M | fund size: 521.08M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming ARGT)

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Israel's Factory Rebound Is a Read on the Economy Nvidia Doesn't Inflate](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32756682c447f68bd2902c137a5cfe&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fisraels-factory-rebound-is-a-read-on-the-economy-nvidia-does-not-inflate-2612%2f&c=1004730702286626693&mkt=en-us)  
  <sub>ainvest, 31h ago</sub>  
  October's 1.5% rebound belongs to the economy the central bank says is still about 4% below trend. Israel's industrial output rose 1.5% in October from September, the Central Bureau of Statistics ...
- [Israel's central bank chief quit two years early. The shekel had already slid for a different reason](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32756682c447f68bd2902c137a5cfe&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fisraels-central-bank-chief-quit-two-years-early-the-shekel-had-already-slid-for-a-different-reason-2612%2f&c=9487711795902196022&mkt=en-us)  
  <sub>ainvest, 15h ago</sub>  
  Bank of Israel Governor Amir Yaron is leaving about two years early, warning that the bank's independence is a national interest.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 111.76 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 112.08 (-0.3%), 50d 112.90 (-1.0%), 200d 121.19 (-7.8%); 50d below 200d
Momentum: RSI(14) 49.5 | MACD 0.208 vs signal -0.102 (histogram 0.310)
Returns: 1d -1.8% | 5d -1.5% | 1m +7.5% | 3m -7.9%
52-week range: 101.51 - 137.69 (now 28.3% of the way up)
Volatility: ATR(14) 2.15 (1.9% of price) | annualised 20d 28.6%
Volume: 0.12x the 20-day average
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
Weighted price target: +31.0% above the current prices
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
Shares outstanding: 2.55M | fund size: 284.99M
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.44 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 40.31 (+0.3%), 50d 42.04 (-3.8%), 200d 41.19 (-1.8%); 50d above 200d
Momentum: RSI(14) 48.3 | MACD -0.607 vs signal -0.806 (histogram 0.199)
Returns: 1d -0.3% | 5d +3.3% | 1m -0.3% | 3m -9.5%
52-week range: 34.48 - 45.76 (now 52.8% of the way up)
Volatility: ATR(14) 0.70 (1.7% of price) | annualised 20d 28.2%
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
Ratings by weight: buy 84.7% | hold 15.3% | sell 0.0% (mean 2.16 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.9% above the current prices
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
Share count change: 1 week: -5.4% (-73.55M) over 7d | 1 month: +28.0% (280.35M) over 30d | 3 months: +66.5% (511.55M) over 90d
Shares outstanding: 31.68M | fund size: 1.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming EPOL)

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Australia ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32758034b04d538cfe73a74bc6a64b&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-australia-etf-us4642861037&c=14460139732865322138&mkt=en-us)  
  <sub>Business Insider, 10h ago</sub>  
  Latest quote: 27.04-0.17 (-0.64%) No data available Try again later Snapshot Updated Dec 28, 2026 09:36:01 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.05 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 27.38 (-1.2%), 50d 28.22 (-4.1%), 200d 28.77 (-6.0%); 50d below 200d
Momentum: RSI(14) 45.5 | MACD -0.428 vs signal -0.481 (histogram 0.052)
Returns: 1d -0.6% | 5d +3.4% | 1m -1.2% | 3m -5.1%
52-week range: 25.60 - 30.43 (now 30.0% of the way up)
Volatility: ATR(14) 0.39 (1.5% of price) | annualised 20d 22.6%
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
Weighted price target: -6.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 63.60M | fund size: 1.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.91 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 57.49 (+0.7%), 50d 58.77 (-1.5%), 200d 58.70 (-1.3%); 50d above 200d
Momentum: RSI(14) 52.0 | MACD -0.307 vs signal -0.517 (histogram 0.210)
Returns: 1d -0.3% | 5d +2.4% | 1m +1.8% | 3m -2.0%
52-week range: 53.21 - 62.64 (now 49.8% of the way up)
Volatility: ATR(14) 0.76 (1.3% of price) | annualised 20d 16.2%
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
Ratings by weight: buy 87.0% | hold 13.0% | sell 0.0% (mean 2.18 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 94.80M | fund size: 5.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming EWC)

### Sweden (EWD) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 50.57 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 50.45 (+0.2%), 50d 51.09 (-1.0%), 200d 51.18 (-1.2%); 50d below 200d
Momentum: RSI(14) 50.4 | MACD -0.199 vs signal -0.381 (histogram 0.182)
Returns: 1d -2.2% | 5d +3.0% | 1m +0.5% | 3m -0.7%
52-week range: 46.79 - 54.72 (now 47.7% of the way up)
Volatility: ATR(14) 0.81 (1.6% of price) | annualised 20d 21.5%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.94 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +6.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 7.65M | fund size: 386.86M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming EWD)

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.83 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 40.12 (+1.8%), 50d 41.02 (-0.5%), 200d 41.79 (-2.3%); 50d below 200d
Momentum: RSI(14) 54.2 | MACD -0.141 vs signal -0.366 (histogram 0.224)
Returns: 1d -1.0% | 5d +3.7% | 1m +1.9% | 3m -3.1%
52-week range: 38.08 - 44.59 (now 42.2% of the way up)
Volatility: ATR(14) 0.55 (1.3% of price) | annualised 20d 17.9%
Volume: 0.06x the 20-day average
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
Weighted price target: +17.4% above the current prices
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
Shares outstanding: 79.50M | fund size: 3.25B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming EWG)

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.62 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 55.05 (+1.0%), 50d 55.87 (-0.4%), 200d 58.20 (-4.4%); 50d below 200d
Momentum: RSI(14) 51.8 | MACD -0.242 vs signal -0.504 (histogram 0.262)
Returns: 1d -1.6% | 5d +3.9% | 1m +2.0% | 3m -7.4%
52-week range: 50.70 - 63.35 (now 38.9% of the way up)
Volatility: ATR(14) 0.86 (1.6% of price) | annualised 20d 22.5%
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
Weighted price target: +17.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 8.55M | fund size: 475.59M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWI)

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Japan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327561b87e46c59f70ef09a10f8dbf&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-japan-etf-us46434g8226&c=13681968954991906737&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live iShares MSCI Japan ETF price, chart, historical prices and fund holdings from Markets Insider.
- [BOJ Raised Concerns on Weak Yen at December Meeting](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327561b87e46c59f70ef09a10f8dbf&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fboj-raised-concerns-on-weak-yen-at-december-meeting-2612%2f&c=11809215169552269928&mkt=en-us)  
  <sub>ainvest, 15h ago</sub>  
  BOJ's December meeting record shows board members treating the weak yen as an inflation risk. The BOJ raised its rate to 1.5% on Dec.
- [ASIA MIDDAY MOVES | Chip Stocks Weigh on Asia as Trump Lets Export-Control Bill Take Effect; Hang Seng Tech Falls 2.49%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327561b87e46c59f70ef09a10f8dbf&url=https%3a%2f%2fwww.binance.com%2fen%2fsquare%2fpost%2f12-28-2026-asia-midday-moves-chip-stocks-weigh-on-asia-as-trump-lets-export-control-bill-take-effect-hang-seng-tech-falls-2-49-403624771472799&c=2175793549971476227&mkt=en-us)  
  <sub>Binance, 18h ago</sub>  
  According to Yonhap, Sina Finance and CNA, Tokyo's Nikkei 225 ended the morning session down 235.45 points at 60,009.59, briefly dipping below the 60,000 mark, while the TOPIX fell 8.84 points to 3,90 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 88.97 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 88.98 (-0.0%), 50d 90.43 (-1.6%), 200d 91.98 (-3.3%); 50d below 200d
Momentum: RSI(14) 49.1 | MACD -0.321 vs signal -0.676 (histogram 0.355)
Returns: 1d -1.0% | 5d +0.4% | 1m +2.0% | 3m -8.1%
52-week range: 80.74 - 99.32 (now 44.3% of the way up)
Volatility: ATR(14) 1.34 (1.5% of price) | annualised 20d 21.6%
Volume: 0.02x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.65 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 227.85M | fund size: 20.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Switzerland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32756e3aaf481bbb8face4282df06e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-switzerland-etf-us4642867497&c=8741580649413279556&mkt=en-us)  
  <sub>Business Insider, 13h ago</sub>  
  Latest quote: 62.80-0.51 (-0.80%) No data available Try again later Snapshot Updated Dec 28, 2026 09:38:01 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.91 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 62.39 (+0.8%), 50d 63.31 (-0.6%), 200d 61.97 (+1.5%); 50d above 200d
Momentum: RSI(14) 53.0 | MACD -0.259 vs signal -0.433 (histogram 0.174)
Returns: 1d -0.6% | 5d +3.1% | 1m -1.8% | 3m +4.1%
52-week range: 56.31 - 66.56 (now 64.4% of the way up)
Volatility: ATR(14) 0.70 (1.1% of price) | annualised 20d 16.1%
Volume: 0.11x the 20-day average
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
Weighted price target: +2.1% above the current prices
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.38 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 60.79 (+1.0%), 50d 62.50 (-1.8%), 200d 65.05 (-5.6%); 50d below 200d
Momentum: RSI(14) 50.2 | MACD -0.305 vs signal -0.626 (histogram 0.321)
Returns: 1d -1.0% | 5d +0.3% | 1m +2.6% | 3m -9.9%
52-week range: 55.33 - 71.61 (now 37.2% of the way up)
Volatility: ATR(14) 0.92 (1.5% of price) | annualised 20d 18.8%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.63 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +46.9% above the current prices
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
Shares outstanding: 5.55M | fund size: 340.66M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming EWN)

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.76 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 55.94 (-0.3%), 50d 57.08 (-2.3%), 200d 58.20 (-4.2%); 50d below 200d
Momentum: RSI(14) 47.5 | MACD -0.582 vs signal -0.734 (histogram 0.152)
Returns: 1d -1.0% | 5d +3.2% | 1m -0.8% | 3m -8.0%
52-week range: 51.63 - 63.23 (now 35.6% of the way up)
Volatility: ATR(14) 0.83 (1.5% of price) | annualised 20d 18.7%
Volume: 0.00x the 20-day average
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
Weighted price target: +11.5% above the current prices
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

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 4 headline(s), none naming EWP)

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [World’s top-performing stock markets in 2026 — did Wall Street keep up?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32758d31bd401aa1ce05569107f622&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fworld-s-top-performing-stock-markets-in-2026-did-wall-street-keep-up%2far-AA2ksici&c=7544659328106343495&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 15h ago</sub>  
  South Korean stocks are poised to be the biggest winners among major global equity markets, with Taiwan coming in second.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 74.45 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 82.49 (-9.8%), 50d 90.87 (-18.1%), 200d 96.35 (-22.7%); 50d below 200d
Momentum: RSI(14) 38.4 | MACD -4.648 vs signal -4.477 (histogram -0.171)
Returns: 1d -1.3% | 5d -5.3% | 1m -10.8% | 3m -34.8%
52-week range: 63.02 - 118.00 (now 20.8% of the way up)
Volatility: ATR(14) 3.83 (5.1% of price) | annualised 20d 71.3%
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
Weighted price target: +67.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 85.00M | fund size: 6.33B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWU - iShares MSCI United Kingdom ETF Momentum Grade & Price Performance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32756990194933882e2511a2d1a81f&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fEWU%2fmomentum%2fperformance&c=12148438570854427478&mkt=en-us)  
  <sub>Seeking Alpha, 23h ago</sub>  
  iShares MSCI United Kingdom ETF (EWU) stock price is 46.40 and iShares MSCI United Kingdom ETF (EWU) 10-day simple moving average is 45.45. iShares MSCI United Kingdom ETF (EWU) stock price is 46.40 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.41 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 46.36 (+0.1%), 50d 46.91 (-1.1%), 200d 46.96 (-1.2%); 50d below 200d
Momentum: RSI(14) 51.1 | MACD -0.292 vs signal -0.369 (histogram 0.077)
Returns: 1d -0.3% | 5d +3.4% | 1m +0.6% | 3m -1.8%
52-week range: 43.85 - 49.39 (now 46.2% of the way up)
Volatility: ATR(14) 0.57 (1.2% of price) | annualised 20d 18.4%
Volume: 0.26x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 67.80M | fund size: 3.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Sheinbaum, AMLO Risk Trump Feud by Backing Cuba](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327593e3704ff7bf6f3a4968adae2e&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fsheinbaum-amlo-risk-trump-feud-by-backing-cuba-2612%2f&c=1483244878496968301&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  Mexican President Claudia Sheinbaum and predecessor Andrés Manuel López Obrador defended Cuba’s sovereignty, rejecting military intervention despite ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.38 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 70.96 (+0.6%), 50d 73.50 (-2.9%), 200d 75.27 (-5.2%); 50d below 200d
Momentum: RSI(14) 49.5 | MACD -0.888 vs signal -1.186 (histogram 0.298)
Returns: 1d +0.2% | 5d +3.6% | 1m -2.7% | 3m -1.4%
52-week range: 67.05 - 81.23 (now 30.5% of the way up)
Volatility: ATR(14) 1.29 (1.8% of price) | annualised 20d 21.9%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.06 on a 1=strong buy to 5=strong sell scale)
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
Shares outstanding: 18.90M | fund size: 1.35B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Kospi Index and EWY ETF outlooks for 2027: Will South Korean stocks rebound?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32758918064ac4ae0d23b7450d8b1b&url=https%3a%2f%2finvezz.com%2fnews%2f2026%2f12%2f28%2fkospi-index-and-ewy-etf-outlooks-for-2027-will-south-korean-stocks-rebound%2f&c=11552225197246043709&mkt=en-us)  
  <sub>Invezz, 21h ago</sub>  
  The Korea Composite Stock Price Index (Kospi) and the iShares MSCI South Korea ETF (EWY) have had a rollercoaster ride in 2026.
- [World’s top-performing stock markets in 2026 — did Wall Street keep up?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32758918064ac4ae0d23b7450d8b1b&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fworld-s-top-performing-stock-markets-in-2026-did-wall-street-keep-up%2far-AA2ksici&c=7544659328106343495&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 15h ago</sub>  
  South Korean stocks are poised to be the biggest winners among major global equity markets, with Taiwan coming in second.
- [Korea topped 2026's market rankings and then gave back 42% of the rally](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32758918064ac4ae0d23b7450d8b1b&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fkorea-topped-2026-s-market-rankings-and-then-gave-back-42-percent-of-the-rally-2612%2f&c=16421220685201084930&mkt=en-us)  
  <sub>ainvest, 14h ago</sub>  
  Shares MSCI South Korea ETF (EWY) returned 30.3% in 2026 but closed 42.2% below its June 18 high, trailing only Nvidia among 49 funds in drawdown.
- [iShares MSCI South Korea ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32758918064ac4ae0d23b7450d8b1b&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fewy&c=790452059397338268&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live iShares MSCI South Korea ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Who Had It Best in Asia in 2026? The Index and the Median Stock Disagree](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32758918064ac4ae0d23b7450d8b1b&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fwho-had-it-best-in-asia-in-2026-the-index-and-the-median-stock-disagree-2612%2f&c=14144893698432681972&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  Asia's 2026 rankings masked extreme concentration and deep drawdowns, with South Korea's KOSPI up 34.2% in dollars but 70% of Korean stocks falling.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 123.80 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 136.93 (-9.6%), 50d 141.80 (-12.7%), 200d 164.50 (-24.7%); 50d below 200d
Momentum: RSI(14) 40.1 | MACD -5.571 vs signal -4.777 (histogram -0.794)
Returns: 1d -2.3% | 5d -1.3% | 1m -4.2% | 3m -32.6%
52-week range: 95.84 - 219.20 (now 22.7% of the way up)
Volatility: ATR(14) 5.83 (4.7% of price) | annualised 20d 73.4%
Volume: 0.10x the 20-day average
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 75.60M | fund size: 9.36B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [ETF DO BRASIL EWZ OPERA EM QUEDA, SEGUINDO NY APÓS ATAQUE DOS EUA CONTRA CUBA](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32758fce6f4320bde32964ee141efb&url=https%3a%2f%2fbahiaeconomica.com.br%2feconomia-e-politica%2fetf-do-brasil-ewz-opera-em-queda-seguindo-ny-apos-ataque-dos-eua-contra-cuba-215198&c=12653391439245382784&mkt=en-us)  
  <sub>Bahia Economica, 13h ago</sub>  
  Foto: FreePik O EWZ, iShares MSCI Brazil, ETF (fundo de índice) que representa os ADRs (recibo das ações de empresas listadas na bolsa de NY) brasileiros, caia cerca de 1% no pré-mercado, às 6h40 ...
- [Semana curta tem Focus e dívida pública; EWZ recua 0,82%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32758fce6f4320bde32964ee141efb&url=https%3a%2f%2fwww.ativovirtual.com.br%2favnews%2fartigos%2fsemana-curta-tem-focus-e-divida-publica-ewz-recua-082&c=12481273465321212873&mkt=en-us)  
  <sub>ativovirtual.com.br, 12h ago</sub>  
  Última semana de 2026 traz Focus e relatório da dívida pública; EWZ cai 0,82% e Ibovespa fechou a 166.987,43 pontos.
- [Ibovespa hoje perde os 166 mil pontos com ataque dos EUA a Cuba e bancos sob pressão](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32758fce6f4320bde32964ee141efb&url=https%3a%2f%2fwww.msn.com%2fpt-br%2fnoticias%2fnoticias%2fibovespa-hoje-perde-os-166-mil-pontos-com-ataque-dos-eua-a-cuba-e-bancos-sob-press%25C3%25A3o%2far-AA2kszml&c=9320786312429140936&mkt=en-us)  
  <sub>Estadão on MSN, 15h ago</sub>  
  Com liquidez reduzida pelo feriado de Ano Novo, investidores acompanham o último Boletim Focus de 2026 e monitoram o cenário fiscal brasileiro e o rali de Wall Street ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.06 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 30.56 (-1.6%), 50d 32.51 (-7.5%), 200d 35.93 (-16.3%); 50d below 200d
Momentum: RSI(14) 43.9 | MACD -0.660 vs signal -0.844 (histogram 0.185)
Returns: 1d -0.9% | 5d +1.3% | 1m -0.3% | 3m -17.0%
52-week range: 28.54 - 43.54 (now 10.1% of the way up)
Volatility: ATR(14) 0.73 (2.4% of price) | annualised 20d 26.3%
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
Weighted price target: +32.3% above the current prices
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
Shares outstanding: 200.55M | fund size: 6.03B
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.36 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 60.44 (-0.1%), 50d 62.22 (-3.0%), 200d 65.89 (-8.4%); 50d below 200d
Momentum: RSI(14) 47.9 | MACD -0.477 vs signal -0.719 (histogram 0.242)
Returns: 1d -1.6% | 5d +1.5% | 1m +2.3% | 3m -6.4%
52-week range: 56.26 - 81.60 (now 16.2% of the way up)
Volatility: ATR(14) 1.26 (2.1% of price) | annualised 20d 25.7%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.83 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +28.3% above the current prices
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
Shares outstanding: 7.90M | fund size: 476.84M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming EZA)

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold Hit a Record Near $5,600 in January and Has Fallen by About a Third Since. These 2 ETFs Let a Retiree Own a Little Without a Safe](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32755e5af844f2b7190b57e1091eec&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fgold-hit-a-record-near-5-600-in-january-and-has-fallen-by-about-a-third-since-these-2-etfs-let-a-retiree-own-a-little-without-a-safe%2far-AA2kqfuB&c=2241839376861949616&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 25h ago</sub>  
  Quick ReadGLD gives retirees the closest thing to owning bullion for a 0.40% fee, while GDX adds miner upside and bigger swings.Newmont and Agnico Eagle anchor GDX's 61 stocks, and fixed mining costs ...
- [The $5,000 gold forecast is a scenario, and the likeliest 2027 case is flat](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32755e5af844f2b7190b57e1091eec&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-5-000-gold-forecast-is-a-scenario-and-the-likeliest-2027-case-is-flat-2612%2f&c=481912927201088649&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  The article argues $5,000 gold forecasts are scenarios, not base cases, with 2027's likeliest path closer to flat. Gold settled at $3,646.70 on Dec.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.31 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 78.56 (-2.9%), 50d 79.98 (-4.6%), 200d 85.79 (-11.1%); 50d below 200d
Momentum: RSI(14) 44.9 | MACD -0.978 vs signal -0.983 (histogram 0.005)
Returns: 1d -1.8% | 5d -1.0% | 1m +3.3% | 3m -13.2%
52-week range: 68.40 - 115.84 (now 16.7% of the way up)
Volatility: ATR(14) 2.69 (3.5% of price) | annualised 20d 36.4%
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
Weighted price target: +20.7% above the current prices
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
Share count change: 1 week: -1.6% (-400.94M) over 7d | 1 month: -2.7% (-677.90M) over 30d | 3 months: -2.2% (-549.25M) over 90d
Shares outstanding: 318.63M | fund size: 24.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the State Street SPDR S&P software & services ETF (XSW)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275426cf441a08458beba08d4b451&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fshould-you-invest-in-the-state-street-spdr-s-p-software-services-etf-xsw%2far-AA2ksFHj&c=9492293349442429730&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Launched on September 28, 2011, the State Street SPDR S&P Software & Services ETF (XSW) is a passively managed exchange traded fund designed to provide a broad exposure to the Technology - Software ...
- [iShares Expanded Tech-Software Sector ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275426cf441a08458beba08d4b451&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-expanded-tech-software-sector-etf-us4642875151&c=7297180070538033476&mkt=en-us)  
  <sub>Insider, 13h ago</sub>  
  Live iShares Expanded Tech-Software Sector ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.19 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 100.77 (+2.4%), 50d 101.67 (+1.5%), 200d 96.43 (+7.0%); 50d above 200d
Momentum: RSI(14) 55.0 | MACD 0.901 vs signal 0.179 (histogram 0.722)
Returns: 1d -1.6% | 5d -1.2% | 1m +8.6% | 3m -2.1%
52-week range: 74.67 - 112.67 (now 75.1% of the way up)
Volatility: ATR(14) 2.70 (2.6% of price) | annualised 20d 30.7%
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
Weighted price target: +19.0% above the current prices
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
Shares outstanding: 12.50M | fund size: 1.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Mutual fund news: What has changed for gold ETF investors in 2026? Learn about the new rules regarding NAV and security.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275865b6d47bd9c6853f9a62b46f6&url=https%3a%2f%2fwww.msn.com%2fen-in%2fmoney%2finvestment%2fmutual-fund-news-what-has-changed-for-gold-etf-investors-in-2026-learn-about-the-new-rules-regarding-nav-and-security%2far-AA2ksdnX&c=13854626319403014062&mkt=en-us)  
  <sub>Newspoint on MSN, 15h ago</sub>  
  The year 2026 brought several significant changes for the Indian mutual fund industry and its investors. The Securities and Exchange Board of India (SEBI) implemented major decisions aimed at ...
- [Gold Price in India: Who Makes Money When Gold Prices Rise?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275865b6d47bd9c6853f9a62b46f6&url=https%3a%2f%2fwww.businessoutreach.in%2fgold-price-in-india-who-benefits%2f&c=9143769631237257596&mkt=en-us)  
  <sub>Business Outreach, 10h ago</sub>  
  Gold prices in India affect investors, jewellers and gold loan companies. Discover who benefits from rising gold prices and who loses.
- [Invesco India Small Cap vs ITI Small Cap Mutual Fund: These schemes topped 3- and 5-year return charts; which would have grown Rs 10,000 monthly SIP more? Check risk ratios](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275865b6d47bd9c6853f9a62b46f6&url=https%3a%2f%2fwww.etnownews.com%2fmutual-funds%2finvesco-india-small-cap-vs-iti-small-cap-mutual-fund-these-schemes-topped-3-and-5-year-return-charts-which-would-have-grown-rs-10000-monthly-sip-more-check-risk-ratios-article-156733017&c=10880715163731712293&mkt=en-us)  
  <sub>ET Now, 14h ago</sub>  
  Let's compare these two funds based on returns, risk ratios, and monthly SIP investment to find out where a Rs 10,000 monthly SIP investment would grow more in 3 and 5 years.
- [iShares MSCI India ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275865b6d47bd9c6853f9a62b46f6&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-india-etf-us46429b5984&c=11751009680191422517&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live iShares MSCI India ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Franklin FTSE India ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275865b6d47bd9c6853f9a62b46f6&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2ffranklin-ftse-india-etf-us35473p7693&c=9012242258267407008&mkt=en-us)  
  <sub>Insider, 18h ago</sub>  
  Live Franklin FTSE India ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.70 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 52.77 (-2.0%), 50d 51.02 (+1.3%), 200d 49.19 (+5.1%); 50d above 200d
Momentum: RSI(14) 43.8 | MACD 0.210 vs signal 0.493 (histogram -0.283)
Returns: 1d -0.5% | 5d -2.3% | 1m -2.8% | 3m +9.8%
52-week range: 45.42 - 54.56 (now 68.7% of the way up)
Volatility: ATR(14) 0.50 (1.0% of price) | annualised 20d 11.3%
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
Weighted price target: +17.2% above the current prices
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
Share count change: 1 week: +1.1% (80.56M) over 7d | 1 month: +29.6% (1.72B) over 30d | 3 months: +4.3% (309.59M) over 90d
Shares outstanding: 145.61M | fund size: 7.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Aerospace & Defense ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32754800594d019a8207a202eff6a0&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fita&c=6720567841939987611&mkt=en-us)  
  <sub>Insider, 8h ago</sub>  
  Live iShares U.S. Aerospace & Defense ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Should you invest in the State Street SPDR S&P aerospace & defense ETF (XAR)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32754800594d019a8207a202eff6a0&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fshould-you-invest-in-the-state-street-spdr-s-p-aerospace-defense-etf-xar%2far-AA2ksIb6&c=582524428025190010&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Launched on September 28, 2011, the State Street SPDR S&P Aerospace & Defense ETF (XAR) is a passively managed exchange traded fund designed to provide a broad exposure to the Industrials - Aerospace ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.75 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 73.09 (+3.6%), 50d 71.06 (+6.6%), 200d 74.81 (+1.2%); 50d below 200d
Momentum: RSI(14) 62.3 | MACD 1.176 vs signal 0.840 (histogram 0.336)
Returns: 1d -0.1% | 5d +3.4% | 1m +10.1% | 3m +8.6%
52-week range: 66.17 - 84.41 (now 52.5% of the way up)
Volatility: ATR(14) 1.41 (1.9% of price) | annualised 20d 23.3%
Volume: 0.07x the 20-day average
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
Weighted price target: +10.8% above the current prices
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
Share count change: 1 week: -6.9% (-865.84M) over 7d | 1 month: -13.0% (-1.76B) over 30d | 3 months: +143.8% (6.94B) over 90d
Shares outstanding: 155.32M | fund size: 11.77B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Transportation ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32754bdb734270b54ee7b0c08af666&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-transportation-average-etf-us4642871929&c=5213877591395758126&mkt=en-us)  
  <sub>Business Insider, 18h ago</sub>  
  Latest quote: 72.59-8.03 (-9.96%) No data available Try again later Snapshot Updated Dec 27, 2026 11:20:01 PM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.26 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 80.39 (-0.2%), 50d 81.26 (-1.2%), 200d 82.13 (-2.3%); 50d below 200d
Momentum: RSI(14) 49.9 | MACD -0.623 vs signal -0.787 (histogram 0.164)
Returns: 1d -0.4% | 5d +2.4% | 1m -1.8% | 3m +1.5%
52-week range: 72.18 - 90.01 (now 45.3% of the way up)
Volatility: ATR(14) 1.38 (1.7% of price) | annualised 20d 22.0%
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
Weighted price target: +23.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 2.80M | fund size: 224.74M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Looking At 3 Big Banks, And A Comment On Regional Banks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327532c5d54fa486ad2c994eeb6f46&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980501-looking-at-3-big-banks-comment-on-regional-banks&c=4648097110554947291&mkt=en-us)  
  <sub>Seeking Alpha, 19h ago</sub>  
  YTD and has been flat since Jan 1, 2022. A better regulatory environment and an easier Fed in the latter half of ’27 could be the double catalyst needed for regional banks ...
- [[ETF 특징주] KRE 증시 반등에도 소외...S&P500 대비 '사상 최저'](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327532c5d54fa486ad2c994eeb6f46&url=https%3a%2f%2fwww.newspim.com%2fnews%2fview%2f20261228000922&c=7962143309192362396&mkt=en-us)  
  <sub>뉴스핌, 11h ago</sub>  
  [서울=뉴스핌] 황숙혜 기자 = 미국 지역은행 섹터의 상대적 가치가 관련 상장지수펀드(ETF) 거래 이래 가장 낮은 수준으로 떨어졌다.야후 파이낸스에 따르면 지난 21일(현지시간) KRE(State Street SPDR S&P Regional Banki ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.47 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 63.68 (-3.5%), 50d 68.43 (-10.2%), 200d 70.69 (-13.0%); 50d below 200d
Momentum: RSI(14) 30.1 | MACD -2.323 vs signal -2.383 (histogram 0.060)
Returns: 1d -0.1% | 5d +0.5% | 1m -12.0% | 3m -12.9%
52-week range: 60.24 - 77.93 (now 7.0% of the way up)
Volatility: ATR(14) 1.15 (1.9% of price) | annualised 20d 16.5%
Volume: 0.04x the 20-day average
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
Weighted price target: +33.2% above the current prices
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
Share count change: 1 week: -0.7% (-30.51M) over 7d | 1 month: +14.1% (500.06M) over 30d | 3 months: +15.4% (540.88M) over 90d
Shares outstanding: 65.80M | fund size: 4.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Saudi market makers: 5 financial institutions cover 189 securities](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32759674824e4da781bd32e279b8f7&url=https%3a%2f%2fwww.argaam.com%2fen%2farticle%2farticledetail%2fid%2f1964036&c=4632971818578010076&mkt=en-us)  
  <sub>Argaam, 12h ago</sub>  
  Five financial institutions act as market makers for 189 securities in the Saudi market, comprising shares of 187 companies and units of two REITs, ac ...
- [Al Yamamah Steel Industries' FY26 Attributable Net Profit, Revenue Rise](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32759674824e4da781bd32e279b8f7&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fal-yamamah-steel-industries-fy26-attributable-net-profit-revenue-rise-ce7959dbd188f523&c=1983839627245679351&mkt=en-us)  
  <sub>MarketScreener, 10h ago</sub>  
  Al Yamamah Steel Industries Co. logged 202.3 million Saudi riyals in net profit attributable to shareholders for fiscal 2026, compared with 59.7 million riyals a year ago. EPS moved to 3.98 ...
- [OPEC Monthly Oil Market Report, December 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32759674824e4da781bd32e279b8f7&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980528-opec-monthly-oil-market-report-december-2026&c=16283807620382489391&mkt=en-us)  
  <sub>Seeking Alpha, 14h ago</sub>  
  OPEC 11 output increased by 426 kb/d from October 2026 to November 2026 with the largest increases from Saudi Arabia (308 kb/d), Iraq (90 kb/d), Kuwait (62 kb/d), and Nigeria (27 kb/d).

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.48 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 34.69 (-3.5%), 50d 34.85 (-3.9%), 200d 37.26 (-10.1%); 50d below 200d
Momentum: RSI(14) 31.5 | MACD -0.445 vs signal -0.339 (histogram -0.105)
Returns: 1d -0.9% | 5d -1.9% | 1m -4.1% | 3m -9.4%
52-week range: 33.48 - 40.63 (now 0.0% of the way up)
Volatility: ATR(14) 0.32 (1.0% of price) | annualised 20d 15.8%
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
Share count change: 1 week: -0.8% (-4.47M) over 7d | 1 month: +2.9% (15.31M) over 30d | 3 months: -3.8% (-21.71M) over 90d
Shares outstanding: 16.47M | fund size: 551.40M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [China's industrial profit growth slows sharply in November; Jan-Nov FDI drops 4.6% Y/Y](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327583ed3e46fda27dc6c4f456277f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fchina-s-industrial-profit-growth-slows-sharply-in-november-jan-nov-fdi-drops-4-6-y-y%2far-AA2ks2g1&c=8165454047615391822&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 17h ago</sub>  
  China’s industrial profits rose 14.8% Y/Y to CNY 7.45T in January–November 2026, slowing from 16.0% growth in the first ten months. In November alone, profits grew 4.9% Y/Y, cooling sharply from ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.69 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 46.94 (-0.5%), 50d 48.37 (-3.5%), 200d 53.26 (-12.3%); 50d below 200d
Momentum: RSI(14) 44.2 | MACD -0.427 vs signal -0.607 (histogram 0.180)
Returns: 1d -1.9% | 5d +0.6% | 1m +0.6% | 3m -11.1%
52-week range: 45.88 - 64.26 (now 4.4% of the way up)
Volatility: ATR(14) 0.64 (1.4% of price) | annualised 20d 16.0%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.41 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +66.5% above the current prices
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
Share count change: 1 week: -2.4% (-132.12M) over 7d | 1 month: -1.5% (-83.85M) over 30d | 3 months: -3.3% (-182.79M) over 90d
Shares outstanding: 114.73M | fund size: 5.36B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [US strike on Cuba, chip export curbs cloud market’s Santa rally as Fed minutes loom: 3 charts to watch this week](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32754017564bd5a779eb6268c1ae4a&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fus-strike-on-cuba-chip-export-curbs-cloud-market-s-santa-rally-as-fed-minutes-loom-3-charts-to-watch-this-week%2far-AA2ktSbi&c=4366564789953838404&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 9h ago</sub>  
  The S&P 500 ended last week at a six-week high, gaining 1.78%, but remains about 5% below its October record.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 442.59 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 442.63 (-0.0%), 50d 474.67 (-6.8%), 200d 529.60 (-16.4%); 50d below 200d
Momentum: RSI(14) 47.2 | MACD -6.095 vs signal -10.686 (histogram 4.591)
Returns: 1d -1.4% | 5d -6.0% | 1m +4.8% | 3m -26.2%
52-week range: 360.13 - 668.91 (now 26.7% of the way up)
Volatility: ATR(14) 21.10 (4.8% of price) | annualised 20d 60.1%
Volume: 0.12x the 20-day average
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
Weighted price target: +52.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 11.67M | fund size: 5.17B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Turkey's Confidence Drop Shows Why Cheap Turkish Stocks Can Stay Cheap](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327599a4b7448287cf63003d3ffa2d&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fturkeys-confidence-drop-shows-why-cheap-turkish-stocks-can-stay-cheap-2612%2f&c=9042062291118614798&mkt=en-us)  
  <sub>ainvest, 15h ago</sub>  
  A weaker survey is not the main risk in Turkish stocks. The currency is.
- [Turkey's December Confidence Index Fell. The 39% Rate Matters More](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327599a4b7448287cf63003d3ffa2d&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fturkeys-december-confidence-index-fell-the-39-percent-rate-matters-more-2612%2f&c=14133305903990025286&mkt=en-us)  
  <sub>ainvest, 15h ago</sub>  
  Turkey's economic confidence index fell to 96.5 in December from 98.4 in November, remaining below 100. Retail confidence dropped 5.4 points to 108.2, while services rose to 110.5; manufacturing ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.84 (bar of 2026-12-24), from 499 daily bars
Trend: vs 20d SMA 28.57 (-2.5%), 50d 30.11 (-7.5%), 200d 36.98 (-24.7%); 50d below 200d
Momentum: RSI(14) 38.9 | MACD -0.832 vs signal -0.865 (histogram 0.033)
Returns: 1d +0.9% | 5d +0.7% | 1m -5.4% | 3m -23.5%
52-week range: 27.06 - 43.74 (now 4.7% of the way up)
Volatility: ATR(14) 0.51 (1.8% of price) | annualised 20d 28.2%
Volume: 0.18x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.62 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +35.1% above the current prices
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
Shares outstanding: 15.65M | fund size: 435.70M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 98.16 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 95.82 (+2.4%), 50d 95.00 (+3.3%), 200d 95.16 (+3.2%); 50d below 200d
Momentum: RSI(14) 65.0 | MACD 0.618 vs signal 0.362 (histogram 0.255)
Returns: 1d +0.1% | 5d +2.3% | 1m +2.6% | 3m +8.4%
52-week range: 87.00 - 100.95 (now 80.0% of the way up)
Volatility: ATR(14) 1.20 (1.2% of price) | annualised 20d 12.0%
Volume: 0.06x the 20-day average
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
Weighted price target: +7.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 370.18M | fund size: 36.34B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming VNQ)

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Weight-Loss Wars Heat Up Ahead Of 2027 — NVO, LLY, GPCR, ABBV And AMGN Lead Biotech’s Year-End Watchlist](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327538cde94be4b992e276e10caf1d&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2fweight-loss-wars-heat-ahead-130810157.html&c=18243044805175305102&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Novo will cut Wegovy’s list price by about 50% and Ozempic’s by 35%, while Lilly plans price cuts of up to 71% on two diabetes treatments.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 155.99 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 158.84 (-1.8%), 50d 154.58 (+0.9%), 200d 147.34 (+5.9%); 50d above 200d
Momentum: RSI(14) 48.8 | MACD 0.525 vs signal 0.973 (histogram -0.448)
Returns: 1d -0.7% | 5d -1.5% | 1m -0.4% | 3m -0.4%
52-week range: 118.78 - 169.55 (now 73.3% of the way up)
Volatility: ATR(14) 3.64 (2.3% of price) | annualised 20d 23.1%
Volume: 0.09x the 20-day average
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
Weighted price target: -1.4% above the current prices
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
Share count change: 1 week: -0.3% (-33.87M) over 7d | 1 month: -7.1% (-820.62M) over 30d | 3 months: -5.6% (-637.04M) over 90d
Shares outstanding: 69.15M | fund size: 10.79B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.68 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 98.93 (-3.3%), 50d 99.90 (-4.2%), 200d 102.65 (-6.8%); 50d below 200d
Momentum: RSI(14) 40.7 | MACD -1.566 vs signal -1.163 (histogram -0.403)
Returns: 1d -0.1% | 5d -0.3% | 1m -7.7% | 3m -1.7%
52-week range: 92.84 - 121.36 (now 10.0% of the way up)
Volatility: ATR(14) 2.04 (2.1% of price) | annualised 20d 22.5%
Volume: 0.05x the 20-day average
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
Weighted price target: +7.6% above the current prices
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
Share count change: 1 week: +0.0% (169.14K) over 7d | 1 month: -1.0% (-15.40M) over 30d | 3 months: +18.1% (237.28M) over 90d
Shares outstanding: 16.20M | fund size: 1.55B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming XHB)

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Materials stocks with the highest relative strength index readings in 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275569a9c480da10e2f3ba2134749&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686813-materials-stocks-with-the-highest-relative-strength-index-readings-in-2026&c=136279420310364878&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  Cleveland-Cliffs leads six materials stocks in 2026 RSI rankings at 65, while none reaches the 70 overbought threshold.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 49.71 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 50.15 (-0.9%), 50d 51.05 (-2.6%), 200d 51.01 (-2.6%); 50d above 200d
Momentum: RSI(14) 47.3 | MACD -0.551 vs signal -0.578 (histogram 0.028)
Returns: 1d -0.0% | 5d +1.5% | 1m -2.9% | 3m +0.5%
52-week range: 45.35 - 53.90 (now 51.0% of the way up)
Volatility: ATR(14) 0.83 (1.7% of price) | annualised 20d 21.2%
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
Weighted price target: +12.6% above the current prices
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
Shares outstanding: 71.92M | fund size: 3.58B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [How Is TKO Group's Stock Performance Compared to Other Communication Services Stocks?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32753dffd04f50acc4be00ef3e7a8c&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2ftko-groups-stock-performance-compared-082147174.html&c=10477578800908240789&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  TKO Group has outperformed the Communication Services industry over the past year, and analysts are highly optimistic about the stock’s prospects.
- [Netflix's 12% Rebound Is a Sector Tide Until It Clears $69](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32753dffd04f50acc4be00ef3e7a8c&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fnetflixs-12-percent-rebound-is-a-sector-tide-until-it-clears-69-2612%2f&c=4219596321491196980&mkt=en-us)  
  <sub>ainvest, 16h ago</sub>  
  Netflix closed at $65.59 on Dec. 24 after a seven-session, 12% rebound, facing resistance at $68.69-$68.95. Volume has not confirmed the move, with recent sessions below the 40.3 million-share average ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 116.63 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 111.72 (+4.4%), 50d 107.91 (+8.1%), 200d 111.30 (+4.8%); 50d below 200d
Momentum: RSI(14) 64.7 | MACD 2.477 vs signal 1.748 (histogram 0.729)
Returns: 1d -1.2% | 5d +2.3% | 1m +10.7% | 3m +4.9%
52-week range: 99.90 - 120.08 (now 82.9% of the way up)
Volatility: ATR(14) 2.12 (1.8% of price) | annualised 20d 21.9%
Volume: 0.04x the 20-day average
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
Weighted price target: +20.2% above the current prices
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
Share count change: 1 week: -6.7% (-1.61B) over 7d | 1 month: -6.8% (-1.64B) over 30d | 3 months: -3.2% (-736.54M) over 90d
Shares outstanding: 193.02M | fund size: 22.51B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Energy Stocks Are Up 43% And Still The Cheapest](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32752a819246b8a7e21862e32b1256&url=https%3a%2f%2ffinance.yahoo.com%2fenergy%2farticles%2fenergy-stocks-43-still-cheapest-155507870.html&c=6867738336026394304&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  On 2025 profit, health care costs $27.9, about the same as energy. On 2025 profit, communications, financials and utilities are cheaper than energy, and on 2028 profit, tech, communications and ...
- [Ten most overbought energy stocks heading into year-end 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32752a819246b8a7e21862e32b1256&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2ften-most-overbought-energy-stocks-heading-into-year-end-2026%2far-AA2ktig2&c=12911615984319132600&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 11h ago</sub>  
  As the energy sector heads into the final stretch of 2026, a handful of stocks are showing relatively strong price momentum, with several trading near overbought territory based on their Relative ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.38 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 61.12 (+2.1%), 50d 63.33 (-1.5%), 200d 60.42 (+3.2%); 50d above 200d
Momentum: RSI(14) 54.9 | MACD -0.426 vs signal -0.839 (histogram 0.413)
Returns: 1d +0.5% | 5d +3.9% | 1m +2.4% | 3m +0.5%
52-week range: 44.20 - 70.02 (now 70.4% of the way up)
Volatility: ATR(14) 1.19 (1.9% of price) | annualised 20d 26.7%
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
Weighted price target: +13.7% above the current prices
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
Shares outstanding: 186.42M | fund size: 11.63B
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.95 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 55.42 (+1.0%), 50d 56.25 (-0.5%), 200d 54.49 (+2.7%); 50d above 200d
Momentum: RSI(14) 53.1 | MACD -0.263 vs signal -0.452 (histogram 0.188)
Returns: 1d -0.3% | 5d +1.9% | 1m -1.0% | 3m +3.2%
52-week range: 47.81 - 59.20 (now 71.4% of the way up)
Volatility: ATR(14) 0.77 (1.4% of price) | annualised 20d 16.9%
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
Shares outstanding: 883.44M | fund size: 49.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming XLF)

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 169.48 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 166.55 (+1.8%), 50d 166.41 (+1.8%), 200d 172.36 (-1.7%); 50d below 200d
Momentum: RSI(14) 56.9 | MACD 0.395 vs signal -0.298 (histogram 0.694)
Returns: 1d -0.1% | 5d +2.1% | 1m +4.0% | 3m +0.4%
52-week range: 155.12 - 186.51 (now 45.7% of the way up)
Volatility: ATR(14) 2.71 (1.6% of price) | annualised 20d 22.7%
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
Weighted price target: +17.7% above the current prices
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
Shares outstanding: 136.63M | fund size: 23.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming XLI)

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 165.42 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 161.79 (+2.2%), 50d 168.59 (-1.9%), 200d 173.83 (-4.8%); 50d below 200d
Momentum: RSI(14) 51.4 | MACD -0.281 vs signal -1.917 (histogram 1.637)
Returns: 1d -1.3% | 5d -1.7% | 1m +6.2% | 3m -15.0%
52-week range: 127.50 - 202.00 (now 50.9% of the way up)
Volatility: ATR(14) 4.86 (2.9% of price) | annualised 20d 37.8%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 272.06M | fund size: 45.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming XLK)

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Retail Therapy: Consumer ETFs Diverge As EVGO, GM And Albertsons Rally — ELF, HAS And SIG Drag](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327550ffb54d99bda1cbf0ce2a9c1f&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fretail-therapy-consumer-etfs-diverge-091220170.html&c=11559845825268905389&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  Consumer stocks split during the shortened Dec. 21 to 24 holiday week as traders favored discretionary names over staples. EVgo (EVGO), General Motors (GM) and Albertsons (ACI) led weekly gainers on ...
- [State Street Consumer Staples Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327550ffb54d99bda1cbf0ce2a9c1f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-consumer-staples-select-sector-spdr-etf-us81369y3080&c=16616874451488262208&mkt=en-us)  
  <sub>Insider, 12h ago</sub>  
  Live State Street Consumer Staples Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.52 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 89.83 (-0.3%), 50d 89.94 (-0.5%), 200d 85.33 (+4.9%); 50d above 200d
Momentum: RSI(14) 50.2 | MACD -0.468 vs signal -0.333 (histogram -0.135)
Returns: 1d +0.6% | 5d +0.4% | 1m -3.0% | 3m +8.8%
52-week range: 76.62 - 92.68 (now 80.3% of the way up)
Volatility: ATR(14) 1.30 (1.5% of price) | annualised 20d 15.7%
Volume: 0.05x the 20-day average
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
Weighted price target: +7.5% above the current prices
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
Shares outstanding: 210.17M | fund size: 18.81B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLV Or XLU: What Retirees Get From $100,000](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327553e2c04b28bffa5b5e8981a415&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fxlv-xlu-retirees-100-000-155507199.html&c=2228374537806660111&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  XLV holds the big US drug makers and health insurers. It returned 19% in 2026. XLU holds the companies that send your power bill. It returned 5%. Now you are tempted to sell the slow one and buy the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.83 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 43.29 (+1.2%), 50d 43.21 (+1.4%), 200d 43.99 (-0.4%); 50d below 200d
Momentum: RSI(14) 57.8 | MACD 0.015 vs signal -0.068 (histogram 0.083)
Returns: 1d +0.3% | 5d +2.0% | 1m +0.5% | 3m +11.7%
52-week range: 39.25 - 47.73 (now 54.0% of the way up)
Volatility: ATR(14) 0.55 (1.3% of price) | annualised 20d 16.5%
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
Weighted price target: +10.3% above the current prices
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
Shares outstanding: 163.27M | fund size: 7.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the iShares US Healthcare ETF (IYH)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327535aa274e8d9a9280ebaec0c266&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fshould-you-invest-in-the-ishares-us-healthcare-etf-iyh%2far-AA2ksE2P&c=8663961503752082276&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Looking for broad exposure to the Healthcare - Broad segment of the equity market? You should consider the iShares U.S. Healthcare ETF (IYH), a passively managed exchange traded fund launched on June ...
- [XLV Or XLU: What Retirees Get From $100,000](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327535aa274e8d9a9280ebaec0c266&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fxlv-xlu-retirees-100-000-155507199.html&c=2228374537806660111&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  XLV holds the big US drug makers and health insurers. It returned 19% in 2026. XLU holds the companies that send your power bill. It returned 5%. Now you are tempted to sell the slow one and buy the ...
- [THW: 10% Managed Distribution Policy With Discount Looking More Appealing](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b327535aa274e8d9a9280ebaec0c266&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980571-thw-10-percent-managed-distribution-policy-with-discount-looking-more-appealing&c=2347794141608359080&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  The abrdn World Healthcare Fund offers global healthcare exposure, an attractive monthly distribution, and a discount that has been widening.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 181.21 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 180.74 (+0.3%), 50d 182.11 (-0.5%), 200d 163.86 (+10.6%); 50d above 200d
Momentum: RSI(14) 51.9 | MACD -0.647 vs signal -0.757 (histogram 0.110)
Returns: 1d -0.1% | 5d +1.8% | 1m -1.3% | 3m +5.8%
52-week range: 142.84 - 189.66 (now 82.0% of the way up)
Volatility: ATR(14) 2.72 (1.5% of price) | annualised 20d 15.5%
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
Weighted price target: +14.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 197.42M | fund size: 35.77B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Retail therapy: Consumer ETFs diverge as EVGO, GM and Albertsons rally — ELF, HAS and SIG drag](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32754dbd954f57ab52211af9e7632b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fretail-therapy-consumer-etfs-diverge-as-evgo-gm-and-albertsons-rally-elf-has-and-sig-drag%2far-AA2ksMXr&c=19299635009741713&mkt=en-us)  
  <sub>Stocktwits on MSN, 14h ago</sub>  
  XLP slipped 0.2% in the Dec. 21 to Dec. 24 week for a fourth straight decline, while XLY rose 1.1% for a second consecutive weekly gain. ・EVgo, General Motors and Albertsons led weekly consumer ...
- [Should you invest in the First Trust Consumer Discretionary AlphaDEX ETF (FXD)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32754dbd954f57ab52211af9e7632b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fshould-you-invest-in-the-first-trust-consumer-discretionary-alphadex-etf-fxd%2far-AA2ktiKl&c=9671800839774797258&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Looking for broad exposure to the Consumer Discretionary - Broad segment of the equity market? You should consider the First Trust Consumer Discretionary AlphaDEX ETF (FXD), a passively managed ...
- [Fidelity's Consumer Discretionary Commentary: A Two-Stock Sector in a Yield Surge](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32754dbd954f57ab52211af9e7632b&url=https%3a%2f%2fwww.ainvest.com%2fnews%2ffidelitys-consumer-discretionary-commentary-a-two-stock-sector-in-a-yield-surge-2612%2f&c=2814994574443701886&mkt=en-us)  
  <sub>ainvest, 14h ago</sub>  
  Fidelity Select Consumer Discretionary 861073-- Portfolio (FSCPX) trailed its benchmark in Q3 2026, when the MSCI MSCI-- U.S. IMI Consumer Discretionary 25/50 Index fell 7.79% versus the S&P 500's ...
- [These consumer discretionary stocks are approaching overbought territory at year-end](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b32754dbd954f57ab52211af9e7632b&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686862-these-consumer-discretionary-stocks-are-approaching-overbought-territory-at-year-end&c=4450175799325111174&mkt=en-us)  
  <sub>Seeking Alpha, 8h ago</sub>  
  ADT tops 10 consumer discretionary stocks by RSI at 79; Cricut scores 72 and Domino's reaches the 70 threshold for overbought conditions.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 118.18 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 117.56 (+0.5%), 50d 117.31 (+0.7%), 200d 115.54 (+2.3%); 50d above 200d
Momentum: RSI(14) 53.2 | MACD 0.135 vs signal -0.113 (histogram 0.248)
Returns: 1d -0.7% | 5d +0.4% | 1m +0.6% | 3m +8.4%
52-week range: 105.66 - 124.52 (now 66.4% of the way up)
Volatility: ATR(14) 1.92 (1.6% of price) | annualised 20d 17.0%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.82 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 37d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 120.25M | fund size: 14.21B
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.47 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 10.76 (-2.7%), 50d 11.09 (-5.6%), 200d 10.51 (-0.4%); 50d above 200d
Momentum: RSI(14) 40.3 | MACD -0.109 vs signal -0.121 (histogram 0.012)
Returns: 1d -2.3% | 5d -3.3% | 1m -5.4% | 3m -6.8%
52-week range: 9.02 - 12.47 (now 42.0% of the way up)
Volatility: ATR(14) 0.18 (1.7% of price) | annualised 20d 19.5%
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

```text
Cost of holding this fund instead of sugar itself: -6.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -6.8%, commodity -1.7%, gap -5.1% | 6 months: fund +6.9%, commodity +20.2%, gap -13.2% | 12 months: fund +5.9%, commodity +12.3%, gap -6.4%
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
Share count change: 1 week: -1.9% (-731.30K) over 7d | 1 month: -34.8% (-20.26M) over 30d | 3 months: -29.1% (-15.63M) over 90d
Shares outstanding: 3.63M | fund size: 38.01M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming CANE)

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Calbee Shareholder Oasis Management Raises Stake](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275b31b274884a0392057f6afd75f&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fcalbee-shareholder-oasis-management-raises-stake-ce7959dbdc8ef023&c=4328487760588428265&mkt=en-us)  
  <sub>MarketScreener, 18h ago</sub>  
  Calbee Inc is a Japan-based company mainly engaged in the manufacture and sale of potato-based, wheat-based, and corn-based snacks and cereal foods. The Food Manufacturing and Sal ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 16.75 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 17.07 (-1.9%), 50d 17.25 (-2.9%), 200d 18.08 (-7.4%); 50d below 200d
Momentum: RSI(14) 40.6 | MACD -0.133 vs signal -0.150 (histogram 0.017)
Returns: 1d -1.6% | 5d -0.5% | 1m -2.7% | 3m -14.2%
52-week range: 16.47 - 20.29 (now 7.3% of the way up)
Volatility: ATR(14) 0.23 (1.4% of price) | annualised 20d 14.8%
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
Cost of holding this fund instead of corn itself: -4.6% a year -- a steady drag
Measured: 3 months: fund -14.2%, commodity -16.1%, gap +1.8% | 6 months: fund +1.7%, commodity +9.2%, gap -7.5% | 12 months: fund -7.3%, commodity -2.7%, gap -4.6%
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
Share count change: 1 week: -2.9% (-3.92M) over 7d | 1 month: +25.0% (26.37M) over 30d | 3 months: -5.5% (-7.65M) over 90d
Shares outstanding: 7.88M | fund size: 132.02M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Copper (CPER) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Copper prices face a 2027 tariff test as million-ton US stockpile starves China](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275aab60641108b243d5bf30544dd&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fcopper-prices-face-a-2027-tariff-test-as-million-ton-us-stockpile-starves-china%2far-AA2kq7ls&c=6217775320598063098&mkt=en-us)  
  <sub>Benzinga on MSN, 31h ago</sub>  
  Copper prices face a pivotal 2027 tariff test after traders pulled over 1 million metric tons into U.S. warehouses. That historic hoarding has left China physically starved and turned a routine ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.45 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 32.75 (-0.9%), 50d 35.47 (-8.5%), 200d 37.54 (-13.6%); 50d below 200d
Momentum: RSI(14) 40.4 | MACD -0.772 vs signal -0.990 (histogram 0.218)
Returns: 1d -0.9% | 5d +0.2% | 1m -0.2% | 3m -18.2%
52-week range: 31.47 - 41.43 (now 9.8% of the way up)
Volatility: ATR(14) 0.61 (1.9% of price) | annualised 20d 23.4%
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
Cost of holding this fund instead of copper itself: -4.4% a year -- a steady drag
Measured: 3 months: fund -18.2%, commodity -16.9%, gap -1.3% | 6 months: fund -12.8%, commodity -10.5%, gap -2.3% | 12 months: fund -5.1%, commodity -0.8%, gap -4.4%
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
Share count change: 1 week: -3.3% (-16.73M) over 7d | 1 month: -23.6% (-149.84M) over 30d | 3 months: -19.4% (-116.65M) over 90d
Shares outstanding: 14.93M | fund size: 484.56M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold Hit a Record Near $5,600 in January and Has Fallen by About a Third Since. These 2 ETFs Let a Retiree Own a Little Without a Safe](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275a6fb854d6fb4c9088187465073&url=https%3a%2f%2f247wallst.com%2finvesting%2fetf%2f2026%2f12%2f27%2fgold-hit-a-record-near-5600-in-january-and-has-fallen-by-about-a-third-since-these-2-etfs-let-a-retiree-own-a-little-without-a-safe%2f&c=15047878002746554437&mkt=en-us)  
  <sub>24/7 Wall St., 25h ago</sub>  
  Gold's wild ride this year shook plenty of retirees, yet the appeal of a small diversifier hasn't vanished. Two funds promise exposure without the dealer or the safe, but one comes with a tax twist ...
- [SPY, QQQ, DIA, GLD Slip And USO Gains After Trump Announces ‘Precision Strike’ On Cuba To ‘Eliminate Its Offensive Drone And Missile Program’](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275a6fb854d6fb4c9088187465073&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2farticles%2fspy-qqq-dia-gld-slip-081014650.html&c=12746112312388054281&mkt=en-us)  
  <sub>Yahoo Finance, 15h ago</sub>  
  In a post on Truth Social, Trump said that the attack on Cuba had destroyed a military facility and naval shipyard in the Port of Havana.
- [Robert Kiyosaki’s simplest advice delivered 134% after inflation](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275a6fb854d6fb4c9088187465073&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fmoney%2frobert-kiyosaki-s-simplest-advice-delivered-134-after-inflation%2far-AA2krFdL&c=8815902159971499185&mkt=en-us)  
  <sub>TheStreet on MSN, 22h ago</sub>  
  Robert Kiyosaki told CNN viewers to consider gold in February 2009. $100,000 in GLD grew to about $370,600. Here's what that means for retirees.
- [Gold Up or Down in 15 Minutes? The Evidence Says Coin Flip](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275a6fb854d6fb4c9088187465073&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fgold-up-or-down-in-15-minutes-the-evidence-says-coin-flip-2612%2f&c=11452229596933640664&mkt=en-us)  
  <sub>ainvest, 9h ago</sub>  
  The article argues 15-minute gold direction is a coin flip, with GLD rising in 47.4% of 926 windows and falling in 51.9%.
- [Shark Tank’s Kevin O’Leary Said in 2023 That He Keeps 5% of His Portfolio in Gold. $100,000 in Gold That Day Grew to About $187,800 by Dec. 18, Far Ahead of Bonds](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275a6fb854d6fb4c9088187465073&url=https%3a%2f%2f247wallst.com%2fpersonal-finance%2f2026%2f12%2f27%2fshark-tanks-kevin-oleary-said-in-2023-that-he-keeps-5-of-his-portfolio-in-gold-100000-in-gold-that-day-grew-to-about-187800-by-dec-18-far-ahead-of-bonds%2f&c=10649979371713554918&mkt=en-us)  
  <sub>24/7 Wall St., 23h ago</sub>  
  In March 2023, Kevin O'Leary said he keeps 5% of his portfolio in gold. $100,000 in gold that day grew to about $187,800 by the Dec. 18, 2026 close, well ahead of inflation and bonds.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 328.47 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 337.32 (-2.6%), 50d 350.58 (-6.3%), 200d 389.89 (-15.8%); 50d below 200d
Momentum: RSI(14) 39.7 | MACD -5.320 vs signal -5.350 (histogram 0.030)
Returns: 1d -1.2% | 5d -1.7% | 1m +0.3% | 3m -13.1%
52-week range: 322.87 - 495.90 (now 3.2% of the way up)
Volatility: ATR(14) 6.32 (1.9% of price) | annualised 20d 24.2%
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
Measured: 3 months: fund -13.1%, commodity -13.6%, gap +0.5% | 6 months: fund -10.9%, commodity -10.8%, gap -0.1% | 12 months: fund -20.3%, commodity -20.0%, gap -0.3%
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
Shares outstanding: 260.30M | fund size: 85.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Silver Up or Down in 15 Minutes Is a Coin Flip. The 2026 Deficit Is the Real Puzzle.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275a858aa47388030b34e986cd1b8&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fsilver-up-or-down-in-15-minutes-is-a-coin-flip-the-2026-deficit-is-the-real-puzzle-2612%2f&c=6253914682163733268&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  Public.com’s 15-minute silver contract is a costly coin flip, while silver’s 2026 crash despite a sixth straight deficit is the real puzzle.
- [Gold-ETF mit neuen Abflüssen – Silber-ETF gewinnt 241 Tonnen](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275a858aa47388030b34e986cd1b8&url=https%3a%2f%2fwww.goldreporter.de%2fgold-etf-abfluesse-silber-etf-zufluesse-weihnachten-2026%2fetf%2f264111%2f&c=9687939914792410823&mkt=en-us)  
  <sub>Goldreporter, 13h ago</sub>  
  Vor Weihnachten haben Anleger netto 265 Millionen US-Dollar aus dem größten Gold-ETF abgezogen. Beim Silber-ETF SLV kam es dagegen zu kräftigen Zuflüssen.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 37.62 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 39.28 (-4.2%), 50d 42.92 (-12.4%), 200d 56.68 (-33.6%); 50d below 200d
Momentum: RSI(14) 39.7 | MACD -1.433 vs signal -1.584 (histogram 0.152)
Returns: 1d -1.8% | 5d -2.3% | 1m +1.4% | 3m -31.5%
52-week range: 36.84 - 105.60 (now 1.1% of the way up)
Volatility: ATR(14) 1.38 (3.7% of price) | annualised 20d 44.1%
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
Cost of holding this fund instead of silver itself: -1.4% a year -- a steady drag
Measured: 3 months: fund -31.5%, commodity -31.4%, gap -0.1% | 6 months: fund -28.6%, commodity -27.9%, gap -0.7% | 12 months: fund -42.3%, commodity -40.9%, gap -1.4%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 341.45M | fund size: 12.85B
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.35 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 26.45 (-0.4%), 50d 26.19 (+0.6%), 200d 25.68 (+2.6%); 50d above 200d
Momentum: RSI(14) 49.3 | MACD 0.135 vs signal 0.102 (histogram 0.034)
Returns: 1d -1.8% | 5d -1.2% | 1m +1.4% | 3m -3.7%
52-week range: 21.71 - 28.14 (now 72.2% of the way up)
Volatility: ATR(14) 0.33 (1.2% of price) | annualised 20d 17.8%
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
Cost of holding this fund instead of soybeans itself: -0.3% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -3.7%, commodity -2.6%, gap -1.1% | 6 months: fund +8.8%, commodity +13.2%, gap -4.4% | 12 months: fund +17.7%, commodity +18.0%, gap -0.3%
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
Share count change: 1 week: -3.8% (-1.46M) over 7d | 1 month: -8.1% (-3.25M) over 30d | 3 months: -15.7% (-6.86M) over 90d
Shares outstanding: 1.40M | fund size: 36.81M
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 9.10 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 10.28 (-11.5%), 50d 10.05 (-9.5%), 200d 10.70 (-15.0%); 50d below 200d
Momentum: RSI(14) 35.6 | MACD -0.053 vs signal 0.077 (histogram -0.130)
Returns: 1d -10.2% | 5d -10.5% | 1m -11.7% | 3m -15.7%
52-week range: 9.00 - 16.90 (now 1.2% of the way up)
Volatility: ATR(14) 0.46 (5.1% of price) | annualised 20d 64.0%
Volume: 0.60x the 20-day average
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
Cost of holding this fund instead of natural gas itself: 7.6% a year -- the roll has been paying this fund
Measured: 3 months: fund -15.7%, commodity -6.9%, gap -8.7% | 6 months: fund -20.4%, commodity -12.2%, gap -8.2% | 12 months: fund -26.6%, commodity -34.2%, gap +7.6%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 12.08M | fund size: 109.95M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming UNG)

### Oil (USO) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [SPY, QQQ, DIA, GLD Slip And USO Gains After Trump Announces ‘Precision Strike’ On Cuba To ‘Eliminate Its Offensive Drone And Missile Program’](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275aced3a4b0498fad5b37d81ba97&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2farticles%2fspy-qqq-dia-gld-slip-081014650.html&c=12746112312388054281&mkt=en-us)  
  <sub>Yahoo Finance, 15h ago</sub>  
  In a post on Truth Social, Trump said that the attack on Cuba had destroyed a military facility and naval shipyard in the Port of Havana.
- [US Strike On Cuba Weighs On Stocks — NVDA, SMCI, MSFT, SKHY In Focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3275aced3a4b0498fad5b37d81ba97&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fus-strike-cuba-weighs-on-stocks-nvda-smci-msft-skhy-focus%2fcNdMk7bRa98&c=16326542537114219202&mkt=en-us)  
  <sub>Stocktwits, 11h ago</sub>  
  Oil prices recovered from early losses and traded higher on Monday amid developments in U.S.-Iran diplomatic efforts.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 135.95 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 136.61 (-0.5%), 50d 145.12 (-6.3%), 200d 135.11 (+0.6%); 50d above 200d
Momentum: RSI(14) 46.8 | MACD -1.636 vs signal -2.469 (histogram 0.833)
Returns: 1d -0.1% | 5d -0.5% | 1m -2.8% | 3m -9.4%
52-week range: 67.79 - 169.53 (now 67.0% of the way up)
Volatility: ATR(14) 3.90 (2.9% of price) | annualised 20d 40.8%
Volume: 0.27x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 35d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 119.10M | fund size: 16.19B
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
US Treasury yields: 3-month 4.33% (+0.04 on the week) | 5-year 4.86% (+0.04 on the week) | 10-year 5.02% (+0.04 on the week) | 30-year 5.43% (+0.06 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.38 (+0.09 on the week)
Volatility (VIX): 16.88 (-0.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 19.84 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 20.62 (-3.8%), 50d 21.52 (-7.8%), 200d 23.50 (-15.6%); 50d below 200d
Momentum: RSI(14) 31.8 | MACD -0.481 vs signal -0.499 (histogram 0.019)
Returns: 1d -1.7% | 5d -1.3% | 1m -6.9% | 3m -20.5%
52-week range: 19.84 - 28.00 (now 0.0% of the way up)
Volatility: ATR(14) 0.34 (1.7% of price) | annualised 20d 16.5%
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
Cost of holding this fund instead of wheat itself: -7.2% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -20.5%, commodity -21.2%, gap +0.6% | 6 months: fund -9.0%, commodity -4.7%, gap -4.4% | 12 months: fund -3.1%, commodity +4.1%, gap -7.2%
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
Share count change: 1 week: -2.0% (-4.16M) over 7d | 1 month: -4.5% (-9.78M) over 30d | 3 months: -26.3% (-73.49M) over 90d
Shares outstanding: 10.40M | fund size: 206.26M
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

