# Daily report

**15 Dec 2026, 16:56 Israel time (14:56 UTC)** · 80 names checked · 0 traded · 68 with a problem

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 0 | 7 | 9 |
| Whole-market funds | 14 | 0 | 0 | 14 |
| Sector and country funds | 41 | 0 | 4 | 37 |
| Commodities | 9 | 0 | 1 | 8 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| Oil (USO) · Commodity | **Sold part.** Sold 9 of 28 shares at +1.00R, 19 still held. Stop-loss raised 137.92 → 137.00. |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +1.90R, following the price. Stop-loss raised 768.07 → 768.37. |
| HDFC Bank (HDB) · Company | **Stop raised.** At +5.29R, following the price. Stop-loss raised 27.46 → 27.66. |
| Microsoft (MSFT) · Company | **Stop raised.** At +1.24R, following the price. Stop-loss raised 470.84 → 463.12. |
| Nvidia (NVDA) · Company | **Stop raised.** At +0.34R, following the price. Stop-loss raised 144.59 → 141.22. |
| Royal Bank of Canada (RY) · Company | **Stop raised.** Reached +1.45R; too small to split, so only the stop moved. Stop-loss raised 189.15 → 185.13. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.47R, holding 74 shares. Stop-loss 66.91. |
| ASML (ASML) · Company | **Holding.** -0.10R, holding 2 shares. Stop-loss 1223.31. |
| India (INDA) · Sector or country | **Holding.** -0.50R, holding 2 shares. Stop-loss 53.73. |
| Defence and aerospace (ITA) · Sector or country | **Holding.** +0.59R, holding 97 shares. Stop-loss 70.73. |
| Procter & Gamble (PG) · Company | **Holding.** +1.79R, holding 2 shares. Stop-loss 171.94. |
| US media and communication (XLC) · Sector or country | **Holding.** +0.98R, holding 44 shares. Stop-loss 106.95. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML and Lam Research Stock Fall as Congress Moves to Curb Chip-Equipment Sales to China](https://finance.yahoo.com/technology/articles/asml-lam-research-stock-fall-130759836.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  A single clause in a defense bill rattled chipmakers' suppliers, but the real threat to ASML may not be the sales ban everyone is watching.
- [Taiwan Semiconductor Manufacturing vs. ASML: Which AI Stock Will Outperform in 2027?](https://www.google.com/goto?url=CAESqQEBxCJF1_HjM4d9z1rhhL6-oBn5_cR6xHNFF-MHCWA78x0Q-RMTAxyQOYMCiVDdZPx8Hz8aBLZ6oSG1g7Y4Va1qfIFuFCxRk7Gbb8l0eHNkqdZQhw6ydu0OCqSsGZbI98qaD_sfX74bdKDfKBrzgfzA3xt4cpTkPFvUgPxYbLFDh_hWqp05VbiGWdZs0O1P1L5L7u_2vJD38pfqSHUHDCNWLs4l2TJMSGT5&gsessionid=VD1XNpWrCpwEz5en4zwa0BiR0Bx0XrL3MeFC5EiTijdWutsYwtYsbA)  
  <sub>Nasdaq, 17 hours ago</sub>  
  TSMC is poised to see strong growth as the AI infrastructure buildout continues. ASML has a monopoly on the EUV machines needed to make advanced logic chips...
- [Netherlands to Challenge U.S. MATCH Act Curbing ASML's China Sales](https://www.google.com/goto?url=CAESkgEBxCJF1yPZG-8pk2WTokp95XgwGxX7vLbN3PdfJEDTP83SQEY51C5we-p2mQJQa7X-8NLQs7IMtpUJetpP9h-pQGYUD5s9KUroeeNXfe06fy7P-bgly2nBAxRCK_ERKM8C0zgXiTxWETdl6qBNWFHHENkrfpPATllXIDRmLtZd7Vaod0MNKQC3oMQvsOgGP6z64A&gsessionid=VD1XNpWrCpwEz5en4zwa0BiR0Bx0XrL3MeFC5EiTijdWutsYwtYsbA)  
  <sub>Briefs Finance, 18 hours ago</sub>  
  Dutch leaders will press the U.S. at the G20 to oppose the MATCH Act, which could restrict ASML's sales and servicing in China and hit revenues.
- [BofA Updates ASML Forecasts Amid FY28 Memory Downturn Concerns](https://www.google.com/goto?url=CAESrgEBxCJF19MejqDWFxlTX5Y8UZOcHx7DnfojTWUdQmqfJWHH25G9x7zmCgjpEYcyvqezp0nrKtEUNzxfZVFogBUHdxifWaahDrJPXEefgQUby4qu8d6MF08Ay3qBGA77sNSr5cAwr5n30N_dgZrNzBs4CYqiOLUCaKoYLrN2QeBSUlCnMfh9kSAQNpIGWEtW6GMeWn7P70bg4ePjCcgq1Yh70HHw3rIDJB3nvY2S__I&gsessionid=VD1XNpWrCpwEz5en4zwa0BiR0Bx0XrL3MeFC5EiTijdWutsYwtYsbA)  
  <sub>marketscreener.com, 3 hours ago</sub>  
  BofA Global Research revised its earnings estimates for ASML , including cutting its full-year 2028 projections, cautioning that greater DRAM exposure and...
- [Five U.S. Dividend Stocks to Watch in 2027: AI Infrastructure and Niche Dominance Are Key, Including ASML and S&P Global](https://www.google.com/goto?url=CAESfgHEIkXXLLbkBiFLDGqe_5JN-T6_jC8F85Y_bclzdGqa9BDjS4rltWnsyxxuqCjn7zLHo4zdkPvwxRv3X2dojvtWFXwtVdwFu4C1HZHCH2zUflL-NoPN30FKwIyAmTLlFXgUSPQZ0_JhgrenAHBxWyehz9CXwR6GnGPHzi5bgg&gsessionid=VD1XNpWrCpwEz5en4zwa0BiR0Bx0XrL3MeFC5EiTijdWutsYwtYsbA)  
  <sub>BigGo Finance, 6 hours ago</sub>  
  In the U.S. stock market outlook for 2027, high-quality dividend growers that don't rely solely on high yields are drawing attention. ASML Holding has…
- [ASML Faces China Risk as MATCH Act Looms](https://www.google.com/goto?url=CAESkwEBxCJF15jAvK_3Vo1-ndFcEMbfH4XQP_mNFyzS7SYrviiExYRqYvye_V0JO7KXGmp9SsNtmf1D7u5SGjQmE0JGO1Gq8-99bfgBVgRPFovRZmu5yRsKKGk090r8pt8izBDW8yw8-XVhig75HPCv5mM8eooRyfQhC1-KOkBc6b4HOvLT5Axk3vYYOhFmMrLeX39dlgc&gsessionid=VD1XNpWrCpwEz5en4zwa0BiR0Bx0XrL3MeFC5EiTijdWutsYwtYsbA)  
  <sub>Briefs Finance, 17 hours ago</sub>  
  MATCH Act could curb ASML sales and service in China, threatening about 20% of 2026 sales and potentially accelerating China's push into chip equipment.
- [ASML Holding N.V. : UBS remains its Buy rating](https://www.google.com/goto?url=CAESmwEBxCJF10tCMnJlKXpOJVBKx8P39Kpw-bIpq4toDRzTOYGTz2kU6nITYKG772v9SyfKlX30rtp6Y3_EGvqqQEP7YPoRZ515Kyd0DMYpVXhR0uMoB1p_6SQ7gPxylUi8PpVc_274ixBhGrISPus2GGs7ReLIJH8I-YxCg8e2Hj-WbJBBbI93wTrumR2GqHP9YczYitWX2z9cW6-COw&gsessionid=VD1XNpWrCpwEz5en4zwa0BiR0Bx0XrL3MeFC5EiTijdWutsYwtYsbA)  
  <sub>www.marketscreener.com, 3 hours ago</sub>  
  Francois-Xavier Bouvignies from UBS retains his positive opinion on the stock with a Buy rating. Previously set at EUR 2400, the target price is lowered to...
- [ASML Dec 2027 940.000 call (ASML271217C00940000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXEpZ0B8DeJK995WNdH0bC0l8Zd9r9GA4v2BBc1ahMojso120rLfug0fNb7794Agnl6fIoT40cnnVG5m6c1FhlyWV_6Ubp8xAEK1vNsuuLYGoiZmEZIupZYyksorH8UNkYkJBCHfrCkanatbKxpn5O1KOWgA&gsessionid=VD1XNpWrCpwEz5en4zwa0BiR0Bx0XrL3MeFC5EiTijdWutsYwtYsbA)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Interactive chart for ASML Dec 2027 940.000 call (ASML271217C00940000) – analyse all of the data with a huge range of indicators.
- [ASML Holding NV (ASMH.NE) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZgHEIkXXgXPfBj4jla_lM2v919Gi4bc0ryqPb6RS1zeBQH9LITOmUb7D86KaAOcyQh3hBtR36_ioAMhclXCT8YsICocfqCWUoSZacqvo3wuy2B7IyF6qJOdsC_pH5D8FrKqKghc7hg&gsessionid=VD1XNpWrCpwEz5en4zwa0BiR0Bx0XrL3MeFC5EiTijdWutsYwtYsbA)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  ASML Holding NV (ASMH.NE) · -3.37% · -12.28% · -21.38% · 29.11% · 27.01% · 74.37% · 74.37% · Recent News. View More. All

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,293.70 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 1,324.95 (-2.4%), 50d 1,492.67 (-13.3%), 200d 1,591.14 (-18.7%); 50d below 200d
Momentum: RSI(14) 42.1 | MACD -55.668 vs signal -61.573 (histogram 5.904)
Returns: 1d +1.7% | 5d -2.7% | 1m -13.5% | 3m -19.3%
52-week range: 1,015.43 - 1,989.44 (now 28.6% of the way up)
Volatility: ATR(14) 58.49 (4.5% of price) | annualised 20d 58.8%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 498.61B
Valuation: trailing P/E 31.93 | forward P/E 20.21 | P/B 1,110.83 | PEG n/a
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
Price target: mean 1,982.25 (+53.2% vs last close), range 831.78 - 2,826.11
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

- [Caterpillar (CAT) Stock Sees Modest Fair Value Cut As Analyst Views Split](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2151d631c348a8b5102498ba4d8f06&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fcaterpillar-cat-stock-sees-modest-161238145.html&c=16360334189423095168&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  Caterpillar’s analyst fair value estimate has shifted slightly, moving from US$815.26 to US$798.22 as models are refreshed. The adjustment lines up with recent research that highlights a split view, ...
- [Caterpillar’s 35% Drop Over 3 Months: Why One Wall Street Pro Predicts 67% Gains From Here](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2151d631c348a8b5102498ba4d8f06&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f14%2fcaterpillars-35-drop-over-3-months-why-one-wall-street-pro-predicts-67-gains-from-here%2f&c=520099669010240103&mkt=en-us)  
  <sub>24/7 Wall St., 29h ago</sub>  
  Caterpillar keeps posting record results, yet its stock keeps sliding after one paused data center project spooked investors. Is the AI trade cracking, or has the market misjudged a backlog stretching ...
- [Truist Cut Its Caterpillar Target to $781 From $1,027. It Still Sees 47% Upside](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2151d631c348a8b5102498ba4d8f06&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2ftruist-cut-caterpillar-target-781-105231378.html&c=16782357319382339887&mkt=en-us)  
  <sub>Yahoo Finance, 12h ago</sub>  
  Caterpillar (CAT:NYSE) has lost 50% of its value since its June 30 high, and on Dec. 14 Truist cut its price target to $781 from $1,027. It kept its Buy rating, and the new target still sits 47% above ...
- [Cisco, Caterpillar share gains contribute to Dow's nearly 150-point jump](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2151d631c348a8b5102498ba4d8f06&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fcisco-caterpillar-share-gains-contribute-to-dows-nearly-150-point-jump%2far-AA2jxdfn&c=16140823822061544017&mkt=en-us)  
  <sub>MarketWatch on MSN, 31h ago</sub>  
  The Dow Jones Industrial Average is up Monday morning with shares of Cisco and Caterpillar delivering strong returns for the price-weighted average. The Dow is trading 148 points, or 0.3%, higher, as ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 539.80 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 556.78 (-3.1%), 50d 633.41 (-14.8%), 200d 788.38 (-31.5%); 50d below 200d
Momentum: RSI(14) 39.1 | MACD -22.976 vs signal -24.787 (histogram 1.812)
Returns: 1d +1.4% | 5d -4.2% | 1m -10.1% | 3m -31.0%
52-week range: 510.45 - 1,064.90 (now 5.3% of the way up)
Volatility: ATR(14) 23.31 (4.3% of price) | annualised 20d 52.5%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 247.01B
Valuation: trailing P/E 21.19 | forward P/E 16.81 | P/B 11.50 | PEG n/a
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
Price target: mean 788.76 (+46.1% vs last close), range 575.00 - 1,013.00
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

- [Elbit Systems Ltd. (ESLT) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/ESLT/)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  19,909.75% · Previous close 791.51 · Open 813.72 · Bid 729.80 x 100 · Ask 737.98 x 100 · Day's range 798.40 - 823.81 · 52-week range 509.84 - 1,016.06 · Volume...
- [ESLT Jun 2027 640.000 call (ESLT270617C00640000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXj3CCOPy64um6OoXssNJ0FxGRa1wDchWp27q3vtmIRYw6sICS8KA3vh3RyjcRikAqYf9WTTChxsFf-NUXoknTZ0ls2xroSiMaDkbZ8drLhEbeqXQZRrwHP0EESqHWLKyYI8iCzrdgB72IMwq9ArI6uscz6w&gsessionid=yOTnn-NQ9LfMOgLM12rDVOjp9GjLeypNZfgGKpxD8mv6K5iRBykDiA)  
  <sub>Yahoo! Finance Canada, 9 hours ago</sub>  
  Interactive Chart for ESLT Jun 2027 640.000 call (ESLT270617C00640000), analyze all the data with a huge range of indicators.
- [ESLT Jun 2027 800.000 call (ESLT270617C00800000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXaPUuCk6J0qDDdRN7vEEKQrLKHG7jyJzOFy27HDZDJprksv4uS-6kPxfvB6zcANaS2tR_9ssc2kw-wWU3s1qJehIs4fHwU0r_eyYr2hBjd1_9fFXn8PyZSoovivCVXv09LZVI5FiCb5x-Oa47Eg&gsessionid=yOTnn-NQ9LfMOgLM12rDVOjp9GjLeypNZfgGKpxD8mv6K5iRBykDiA)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest ESLT Jun 2027 800.000 call (ESLT270617C00800000) stock quote, history, news and other vital information to help you with your stock trading...
- [ESLT Jun 2027 1100.000 call (ESLT270617C01100000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXWS9unJpvBq6z3bdTOWTS3mG85nNRWqqv71J58XlvSFqBV64cLFyNYdaQFDqcmsDQ23p_L9FrlZnOBk3GaKdCU5zc7QV_1Sd9-G-B5QlebeFV2rRDVkfSclmV1dAb_ZXKY55yfAZNO6SqFBBs8A&gsessionid=yOTnn-NQ9LfMOgLM12rDVOjp9GjLeypNZfgGKpxD8mv6K5iRBykDiA)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest ESLT Jun 2027 1100.000 call (ESLT270617C01100000) stock quote, history, news and other vital information to help you with your stock trading...
- [ESLT Jan 2027 770.000 call (ESLT270115C00770000) stock historical prices and data](https://www.google.com/goto?url=CAESegHEIkXXARVgwhDtlQxloybj3V0xiLwNG-DvAGhZnbm2N_SkR495o2BCtFCnl49OlVuWqQbLDGsQ5rvIpHw6kvsnIjpA_sN1V-Hx7dpukhlSSfqoUxam0IIeThd2F5rj6Bq39X5YtKrH79bhEpZFxN8uMMdkmOX6ObzB&gsessionid=yOTnn-NQ9LfMOgLM12rDVOjp9GjLeypNZfgGKpxD8mv6K5iRBykDiA)  
  <sub>Yahoo Finance Singapore, 9 hours ago</sub>  
  Discover historical prices for ESLT270115C00770000 stock on Yahoo Finance. View daily, weekly or monthly formats back to when ESLT Jan 2027 770.000 call...
- [ESLT Jan 2027 910.000 call (ESLT270115C00910000) interactive stock chart – Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXjcqt5s8RQ5R1vGFbAKkZlY3hk0SJ3J9CcN1BRmYywCdren2dVhJdk2bKFEb_Twq92eTEL7sW6C8FXhvL5gJO-9OjiANUkTCTUUxXpTlFXe9Jp-8zrERBtadej6gtBGBgyI5NFBN9J8I_1hWg9jZfI2bxNQ&gsessionid=yOTnn-NQ9LfMOgLM12rDVOjp9GjLeypNZfgGKpxD8mv6K5iRBykDiA)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  Interactive chart for ESLT Jan 2027 910.000 call (ESLT270115C00910000) – analyse all of the data with a huge range of indicators.
- [ESLT Jun 2027 820.000 call (ESLT270617C00820000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXCnk-2FQQMSj8MjRDlTCFPwu43IZK-UvrrROMClDBq_mqN0uxG_H4DIjfV6OQQJxtE1S_Q2RYoe_S30vtWWDZo9J9QghXhL1Mib0xLHs0GK2-KzpyJBOFjxW5MZKtTwqBJL56ct2tFr7Ni214Ow&gsessionid=yOTnn-NQ9LfMOgLM12rDVOjp9GjLeypNZfgGKpxD8mv6K5iRBykDiA)  
  <sub>Yahoo Finance Singapore, 14 hours ago</sub>  
  Find the latest ESLT Jun 2027 820.000 call (ESLT270617C00820000) stock quote, history, news and other vital information to help you with your stock trading...
- [ESLT Jun 2027 660.000 call (ESLT270617C00660000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX9dFcQoP_4m7pwVRTNKo-AtkRqsCTEPBQ8X3ShfKqJ0GKKF05rHx5ZSMBzbDfiJ7YeirfaznOKSBj8YxX3DTUN1NLnWDNIbe21oj0UwL7JKGHi3IkY7fabNIagzC0_VbeQx5J_aGkknPKtOa-6N80oWLuyA&gsessionid=yOTnn-NQ9LfMOgLM12rDVOjp9GjLeypNZfgGKpxD8mv6K5iRBykDiA)  
  <sub>Yahoo Finance Australia, 6 hours ago</sub>  
  Interactive chart for ESLT Jun 2027 660.000 call (ESLT270617C00660000) – analyse all of the data with a huge range of indicators.
- [ESLT Jun 2027 920.000 call (ESLT270617C00920000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXJmqlBeIr5atLqMwKxDsFrckztl-kZq1uEtiNmCxv0A0nD565tvCDvwQokreOIl_Z6-9TemBAwL_e-PywNVKLe0toFxiy3RUfoXRFHlm7gFmUrUwFx7S09G5RjVc-ggvlAc9ImDcLE9TBwnDHHA&gsessionid=yOTnn-NQ9LfMOgLM12rDVOjp9GjLeypNZfgGKpxD8mv6K5iRBykDiA)  
  <sub>Yahoo Finance Singapore, 11 hours ago</sub>  
  Find the latest ESLT Jun 2027 920.000 call (ESLT270617C00920000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 815.05 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 720.73 (+13.1%), 50d 722.19 (+12.9%), 200d 785.83 (+3.7%); 50d below 200d
Momentum: RSI(14) 69.1 | MACD 21.150 vs signal 8.195 (histogram 12.955)
Returns: 1d +1.8% | 5d +10.2% | 1m +15.3% | 3m +10.4%
52-week range: 513.27 - 1,014.33 (now 60.2% of the way up)
Volatility: ATR(14) 23.34 (2.9% of price) | annualised 20d 38.9%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 38.21B
Valuation: trailing P/E 55.94 | forward P/E 40.01 | P/B 8.36 | PEG n/a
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
Consensus: none (mean n/a on a 1=strong buy to 5=strong sell scale, 6 analysts)
Ratings: 0 strong buy, 1 buy, 5 hold, 0 sell, 0 strong sell
Price target: mean 837.33 (+2.7% vs last close), range 739.00 - 935.00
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
Net: +0 shares | insiders hold 19,307,370 shares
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

- [Amazon, Google unlikely to dump Anthropic stock despite massive lockup expiration](https://finance.yahoo.com/markets/article/amazon-google-unlikely-to-dump-anthropic-stock-despite-massive-lockup-expiration-111716797.html)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Keep an eye on what Google and Amazon do with their Anthropic stock.
- [Is Currency Really Alphabet’s Biggest Problem?](https://www.trefis.com/stock/googl/articles/634978/is-currency-really-alphabet-s-biggest-problem/2026-12-15)  
  <sub>Trefis, 4 hours ago</sub>  
  If you own Alphabet, the past year has been frustrating. You've lost about 14%, dividends included, while the S&P 500 gained about 2%.
- [Anthropic vs. Alphabet: Which Is the Better Artificial Intelligence (AI) Stock to Buy for 2027?](https://www.google.com/goto?url=CAESwQEBxCJF14oOMGom45Ij1PYer7mSkC8pkH_VF6QjtehsnNRi-17_Z839-ZZwhJARFQAylB4AgN_eHytoQDx50wk3ABtKb886QuRrFaRCXBqJwNxdt4Bac7BPNe6SAQx9vGCOOboonuAXBGJwxhAlVIDIgMZgrXNfLmzYHNaDd9u3jPdFL5giD9_PaZEU0aEXoFF8bUJmLaHet-JNpWkWYLQ0qhD3u5qeiF6D_Oa70lO3dpenBXhEhsFlMOC7QvzbpOTA&gsessionid=7OfbullVP-Ob5NvHJjtSQiSNwgDKnJ3FChJvYgXnxInVW4XZILTl5g)  
  <sub>The Motley Fool, 1 hour ago</sub>  
  Anthropic's record-breaking IPO was exciting, but does the stock offer a better risk-reward profile than long-established Alphabet?
- [Alphabet Stock Moves Higher: What's Going On?](https://www.google.com/goto?url=CAESogEBxCJF17h2iQFcHz6ZZ22rGSwNPnUZdWZxHLmd4Rr86HjGUhdbNvFb4xVRrLlJPsQKLyiSQmSZ9O5I9XgSfl13_cLTJWV4gxU6LygEi594uc1jn2IR3eCmDHs3j6ggXUwF8de3FNnaXpaX2PaT9ejBq1rdhQ2uESwHfiUpNMVXzFHWxch5p_9P5TJ_0yZUTximl_lmjyblyP7Gq_gUKaiPohw&gsessionid=7OfbullVP-Ob5NvHJjtSQiSNwgDKnJ3FChJvYgXnxInVW4XZILTl5g)  
  <sub>Benzinga, 21 hours ago</sub>  
  Alphabet Inc. (NASDAQ: GOOG) shares are rising Monday. Some AI-linked stocks gain after a recent selloff over financing concerns.
- [Salesforce Has 41 Buy Ratings and Only One Sell. Is the Selloff Overdone?](https://www.google.com/goto?url=CAES2QEBxCJF1ySRvPJJULdBA01zCqu6wGlAITAbUSkniRQ4kaO1opOWwIeW5yzSfZOjlRBloUENjnbiLfrHRNPN9BeLOJ5yG8vV2Dfr2X-mJmRAIcaynKCuqL5_Kht_zuyQxsj4vbu7PT5Bk4F9O94MC_f1wJUO676dJLMngwcwLlt0tKc8gC8uhw7H_Cs3K1IVZpSk5165vWhHTWW8Ln4jsZmW6tirhsrro2O6n8xqxgoQFQDv7vPbvn7xJnBTI_43wQDmt6lAJB0MRETJBLvcc-NvyC2RXWfAMSbs&gsessionid=7OfbullVP-Ob5NvHJjtSQiSNwgDKnJ3FChJvYgXnxInVW4XZILTl5g)  
  <sub>The Globe and Mail, 1 hour ago</sub>  
  Detailed price information for Alphabet Cl A (GOOGL-Q) from The Globe and Mail including charting and trades.
- [GOOGL December 28th Options Begin Trading](https://www.google.com/goto?url=CAEShAEBxCJF13_JZv8eu-ra22sg5c4feRLagxpDOMWt4TM4uQAA9vJE3vhWv0-T9vo_OU8cbA3jiW0vIm8hiJJyngqhjmKvMI2-yvMQOc7KDclTXnz7eNfyNzvbwm7J2q_VS9kf6u3gAJMCftnkt21fK1fwO-s_VIeNZxHEgfjedVsUv2yRCYc&gsessionid=7OfbullVP-Ob5NvHJjtSQiSNwgDKnJ3FChJvYgXnxInVW4XZILTl5g)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in Alphabet Inc (Symbol: GOOGL) saw new options become available today, for the December 28th expiration. At Stock Options Channel, our YieldBoost...
- [Amazon, Google, Meta, SpaceX to accelerate capex in 2027, moderate in 2028: WF](https://www.google.com/goto?url=CAESqgEBxCJF1-2JzPmif04_DxI2_LndAehm-s-Cb_FpukUYCFqUHG5822_d4bNr15zKJNpfYaymir7_j9yLNPvSqG_wmKnTVRHk1whrY1opvjwaxhhzuZuV9_S1xnmoM5pS-ntO7CJRLBAC2lZYAwCSFeW5X3z66AS9IY5UQpZD2AwkeyM-szxL8uqG9ZvY9DJfWWYvfap0NGJt7-RBeGtTYwaT1B4a_96iC6T-gA&gsessionid=7OfbullVP-Ob5NvHJjtSQiSNwgDKnJ3FChJvYgXnxInVW4XZILTl5g)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Wells Fargo increased its estimates for capital expenditures related to AI capacity buildouts for Amazon (AMZN), Google (GOOG)(GOOGL), Meta (META) and...
- [GOOGL Dec 2026 320.000 call (GOOGL261214C00320000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX87j-my3lfMOKRTLOzlu-LITqYvmg1oZ55c-xIbzU4puqirlZEDXSsB7rzKsTOUsMycEUkLWyc7GTyqqtREY92c0cMyhrQyHfJPufpIHwXoc0tRoaP57Dx-mn-yeNH2H6kSzjlR12JjY8NiC05tM&gsessionid=7OfbullVP-Ob5NvHJjtSQiSNwgDKnJ3FChJvYgXnxInVW4XZILTl5g)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  Find the latest GOOGL Dec 2026 320.000 call (GOOGL261214C00320000) stock quote, history, news and other vital information to help you with your stock...
- [Oracle Shares Gain 1.74% Overnight - Meta Platforms (NASDAQ:META), Alphabet (NASDAQ:GOOGL)](https://www.google.com/goto?url=CAESrAEBxCJF15ZK-IoCAmI2yN1EGk-bnaknxJDQGq1eyRGRisSMgD1UqVpEmhBpfX5UEvOm7M0fQAGlujw5GzufM2fxUx0lMc6RSKyAUCfgVCk2fuGMN-j-RcKq7t_5X0T0rp01NyZzbKrhKTXgoBMI_42bp23uWH2NSgmOR-jf5zyScAj-JctUvE6lChBeBO8DP3Nj-ucUTT6kbjUdPEOoLJMP63GsUWC2xAwbhFKB&gsessionid=7OfbullVP-Ob5NvHJjtSQiSNwgDKnJ3FChJvYgXnxInVW4XZILTl5g)  
  <sub>Benzinga, 10 hours ago</sub>  
  Oracle shares gain 1.74% overnight after strong quarterly earnings, upbeat revenue guidance and robust demand for AI cloud services.
- [Anthropic vs. Nvidia: Which Is the Better AI Stock to Own for the Next 5 Years?](https://www.google.com/goto?url=CAES3gEBxCJF10XtPouXflp6RPFgXUX4Zf3G-5MCfD47g_7j2VJOHrNA2APAQDXo_Nplwo_5QLoiHn5jDrRNKVVvnjNi9fhjz_brWddr_Gle9U_IhGcuv4zE6lQUo6IO-bkthJMd7ASLX7j5cSpZIRxVcBaPRBNU8VUV3ihc829qH_RsAfuUaK4mRXHp5DxgXsWdJ-k693IyS7v9ulOiI3is5a44yhJ04ZNLy8rIk-hIRJVprf9sz3IqEuV02NQX7POGX7XiqfTfHMQoW8qbQjTl4_hHMN-F43HH8yyURctzdA8&gsessionid=7OfbullVP-Ob5NvHJjtSQiSNwgDKnJ3FChJvYgXnxInVW4XZILTl5g)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Detailed price information for Alphabet Cl A (GOOGL-Q) from The Globe and Mail including charting and trades.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 268.58 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 280.23 (-4.2%), 50d 301.97 (-11.1%), 200d 334.62 (-19.7%); 50d below 200d
Momentum: RSI(14) 37.7 | MACD -7.324 vs signal -6.668 (histogram -0.656)
Returns: 1d +0.7% | 5d -5.6% | 1m -9.2% | 3m -21.7%
52-week range: 265.29 - 402.62 (now 2.4% of the way up)
Volatility: ATR(14) 9.76 (3.6% of price) | annualised 20d 45.3%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.30T
Valuation: trailing P/E 14.03 | forward P/E 17.43 | P/B 5.01 | PEG n/a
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
Price target: mean 392.34 (+46.1% vs last close), range 300.00 - 500.00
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

- [HDFC Bank Limited Reports Grant of Equity Stock Options and Restricted Stock Units](https://www.nasdaq.com/articles/hdfc-bank-limited-reports-grant-equity-stock-options-and-restricted-stock-units)  
  <sub>Nasdaq, 3 hours ago</sub>  
  HDFC Bank Limited announced that the Governance, Nomination and Remuneration Committee of the Bank has granted 1,24040 equity stock options to eligible...
- [HDFC Bank Grants Stock Options and Incentive Units | HDB SEC Filing - Form 6-K](https://www.stocktitan.net/sec-filings/HDB/6-k-hdfc-bank-ltd-current-report-foreign-issuer-f4d7b66a7645.html)  
  <sub>StockTitan, 4 hours ago</sub>  
  Eligible employees received the grants on Dec. 14, 2026. After vesting, options lapse if not exercised within four years and units within one year.
- [HDB Fairly Valued by DCF at $30](https://www.google.com/goto?url=CAESgQEBxCJF15Nqhla-Nc9V0bxZUJL87g_qup8bzlG1_xr8Ud1kAg47o_xjA95qPhq5l39SqZp_LdXWot3roacpON8qcLaDQmqtqkOvGZ9EYsHrZjVOxDLRnIl1i2blkjEtmuERcXYVUZXyEVJSglvBD77YCpYvHxObMI-9avD-czNy15s&gsessionid=c9wADmxPIHj6p4OF8YrphIgEd6U5Xs5VAX3kimQryIeG4JsZHCy4PQ)  
  <sub>GuruFocus, 2 hours ago</sub>  
  We ran a discounted cash flow (DCF) analysis on HDFC Bank Ltd (HDB), which trades at $28.60 with a market capitalization of $146997M. The.
- [HDB: SEC Form 6-K filed by HDFC Bank Limited](https://www.google.com/goto?url=CAESjgEBxCJF1yYGoRuJsYDI-kWiGamYi2-PpjIrzBX__FNuPZWUUC_j5vJW5w3T0ivxcCLxqDmd1_T9Y7FLENyOp66iBCl9Uf41rC1lkOFWX0UTM-PpxFLQ749BX0wQJoqYkphU-poTA05_Lyr5cgFIB1Cq2GpJRkY0q2N8KZAinL1nH5YhPnfZ34SaAxjLStu2&gsessionid=c9wADmxPIHj6p4OF8YrphIgEd6U5Xs5VAX3kimQryIeG4JsZHCy4PQ)  
  <sub>Quantisnow, 3 hours ago</sub>  
  HDFC Bank grants 124,040 employee stock options at Rs 867.65 and 3,040 RSUs at Re 1, vesting over four years. Ask Ellis about this story.
- [HDFC Bank Limited Announces Change in Senior Management Personnel](https://www.google.com/goto?url=CAESmgEBxCJF1zxdFpl_ZtYukyoHdIpEfEjasIYt8nRpCOF_mzVx7ZS5Dan4q2ojXuHBTiZEO_Z6htecDQRhYYcZgY6QS7kQWK3uGkEbwwa_b_Sqo0u7OJo5GHk-yWJpr4zNXjft__vBsLJwOVARAHiKfLBXr6Hd2bI5UDcdPOtmh9JKyVKhxZ39cVBOGaByKuJ5_D4HQZ_3bU31j5RV&gsessionid=c9wADmxPIHj6p4OF8YrphIgEd6U5Xs5VAX3kimQryIeG4JsZHCy4PQ)  
  <sub>Nasdaq, 3 hours ago</sub>  
  HDFC Bank Limited announced that Mr. Gourab Roy will superannuate as Group Head – Operations, ATM and Administration of the Bank with effect from the close...
- [India new issue-HDB Financial Services to issue multiple zero-coupon bonds, bankers say](https://www.google.com/goto?url=CAESyAEBxCJF1_Yh2npXsZpV-fpDtF5miHLUwOTZUyaHDjnSFXOHTJHdZyg29ZWJjxS5Lftx2tbbat3apW_vU2-12HHknYfM4Mkna8oJT5qlyJi91F7KFMYxCYrCs2CysP8PdBdYP_Z-3TsKXDVA4VnSFOkC9VtAhowUwThLynhfWPh8SgxnirqeGV3BbMRAKdO17f-N-zV4-aiHLyqwznEWVdcrX5KTXUfmEIciwr6oq0zs14TmvKb2pxRD9lTBRifaCsHoBlRfADX_0w&gsessionid=c9wADmxPIHj6p4OF8YrphIgEd6U5Xs5VAX3kimQryIeG4JsZHCy4PQ)  
  <sub>marketscreener.com, 10 hours ago</sub>  
  Mumbai, Dec 15 - India's HDB Financial Services plans to raise up to 16 billion rupees , which includes a greenshoe option of 9 billion rupees,...
- [HDFC Bank Names N. Srinivasan Group Head of Operations | HDB SEC Filing - Form 6-K](https://www.google.com/goto?url=CAESqAEBxCJF1-08hdxi1qaZIIGtq5GO9nMhVEfcPMG5phDjD2DRxVGOJ9kwEmRmWcy-zaMxufI6m4O8WdbgroR_NZy1hwzjPSWJXgbrQ5fscAbZwXjLOG0r1zSM-ruvl8jGS7qEvQ8YJRn8ZscSXya-ksn7NNsXccVW-aQr6yeifhnP5Op50RB57Crd3qWcaiN_PVK3bzD5pLsdaI-O0P3M1ZFyTEPdmVUhoZM&gsessionid=c9wADmxPIHj6p4OF8YrphIgEd6U5Xs5VAX3kimQryIeG4JsZHCy4PQ)  
  <sub>StockTitan, 4 hours ago</sub>  
  The lending and transaction banking operations head takes over ATM and administration duties on Jan. 1, 2027, after Gourab Roy retires on Dec. 31, 2026.
- [Nearly 4.4 trillion VND changed hands across 3 bank stocks, PNJ shares sold out quickly.](https://www.google.com/goto?url=CAESmgEBxCJF11hs5OoSsnuXIcgwGATr9Tbm7lCciGwqVeuwRbGSTcrey6aqHW2plUw3IYlNOdIENuUI90NYoQNJY4Mg1od8Z3pkm6Bk6tR3hAPkfHdPpAOzhk5lqxhkc7vBTlI--de4OzBaLbzNe6pJl6nQTx8EF7lednwYnoCuEl9KqiA2a93SQhUBMDMN4TgZGM0cxLvlRMgdwHgq&gsessionid=c9wADmxPIHj6p4OF8YrphIgEd6U5Xs5VAX3kimQryIeG4JsZHCy4PQ)  
  <sub>Vietnam.vn, 3 hours ago</sub>  
  Stock market liquidity increased by nearly 28% on December 15th, with a series of large block trades in the banking sector. PNJ shares hit the ceiling price...
- [Man, 37, arrested on same day after woman molested near HDB block](https://www.google.com/goto?url=CAESpAEBxCJF1z-oHVQLNE_fApWf4FnJ-AMu1cTLPV2P4R10sA6vxsOnrGQnfmX4LmXk2ZYFEi6I7nMPlksKebN65VFabrFxmib3Do0izOzLGjVMxZ6c9KKwIw4ZbgT3_zWtd-ocQN_TBA8vQYbyfjWgsrm6t3HMI7FByuCmADnO9AfvRNPB3agloj2RC6yVfyc8_3J4rHq61Y2RJfCrk3R6ukwAKalCfw&gsessionid=c9wADmxPIHj6p4OF8YrphIgEd6U5Xs5VAX3kimQryIeG4JsZHCy4PQ)  
  <sub>联合早报, 9 hours ago</sub>  
  A woman was molested by a stranger near an HDB block in Woodlands. Police swiftly identified the 37-year-old suspect using police camera footage and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.97 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 27.96 (+3.6%), 50d 25.22 (+14.9%), 200d 24.90 (+16.3%); 50d above 200d
Momentum: RSI(14) 67.5 | MACD 0.959 vs signal 1.067 (histogram -0.108)
Returns: 1d +1.3% | 5d +1.3% | 1m +12.2% | 3m +29.4%
52-week range: 21.36 - 36.54 (now 50.1% of the way up)
Volatility: ATR(14) 0.64 (2.2% of price) | annualised 20d 27.6%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 149.05B
Valuation: trailing P/E 18.69 | forward P/E 20.15 | P/B 11.53 | PEG n/a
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
Price target: mean 31.80 (+9.8% vs last close), range 26.20 - 36.00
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

- [JPMorgan Chase & Co. (JPM) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/JPM/)  
  <sub>Yahoo Finance Singapore, 6 hours ago</sub>  
  5,760.10% · Previous close 302.90 · Open 304.10 · Bid -- · Ask -- · Day's range 292.86 - 304.75 · 52-week range 279.10 - 366.50 · Volume 13,906,275 · Avg.
- [JPMorgan Stock Nears a Bear Market After Plunging 19% From Its August High](https://beincrypto.com/jpmorgan-stock-nears-bear-market/)  
  <sub>BeInCrypto, 4 hours ago</sub>  
  JPMorgan stock fell about 2% on Monday to near $296, roughly 19% below its August peak of $364.84. The Fed's hawkish rate hike, Jefferies' earnings cuts,...
- [Goldman Sachs set to lead rivals in US equity capital markets in 2026 - report (GS)](https://www.google.com/goto?url=CAESrgEBxCJF13MiWw3QmlA3cEhVp4W8ACvnbRXO_1-o82kz30LslW-o7NfLKKlewregImy1aP0d3JGMUQJeVxb8j8Tb4VJ0sw-cmKqfFNElyNvpIUt0H8QarHcTto4t3bEaiasd-1kp-wawvop6ej3Tem6f5Q4sAIdGmidn69fFAEe6gcACt6EuVlzsorxOueQWaO7yYyU75g-51dvPMAucnIeW5ihrUmt7Xj5BhjpLtvg&gsessionid=gPMadVOn4Bskb2LY9wWJge4wEt4K_siHEEbQheYg4mmq1NOh2YV9Pw)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Bloomberg credits Goldman Sachs with $85.2B of U.S. equity and equity-linked underwriting volume, ahead of Morgan Stanley at $74.9B.
- [JPMorgan Chase (JPM) Stock Looks Reasonable Despite A 40% Undervalued View](https://www.google.com/goto?url=CAESuwEBxCJF17nSwAQsroqpZW0-KWXGp4UOg0bSgXBvMhj5FD2Q-DMGgJmVlclICAzKh-a4mWu0lsSynZ2csIQHl-9B9ns73NvELNP0gKZegNSSG3O1O7QQ6ehdukxSPhecgqZhcHSMC8HtFYxkQb2DGQQVHEbd63IkU2oB1hOx3lT89qVH_KeYJXOlNhVIsoTBxYNT2_hjx0ySjfjnhwxNZ68-h8tt6PZY_RJTS1z4Euu655UkIZQQ2IqNDPrG&gsessionid=gPMadVOn4Bskb2LY9wWJge4wEt4K_siHEEbQheYg4mmq1NOh2YV9Pw)  
  <sub>Simply Wall St, 7 hours ago</sub>  
  JPMorgan Chase has pulled back in recent weeks after a long run, which puts fresh focus on whether the current share price lines up with the returns the...
- [Chase Sets Freedom’s Q1 2027 5% Cash Back Categories](https://www.google.com/goto?url=CAEStgEBxCJF1-6z2M8K_rx00G_mF3lI0_op29LxWObjQFw0tJXP7LVt0_yRl8i_8ROayk2qacIJ-Np7V_GiHlPUvp1w3CMGXKP4xobJkkjJDF3VMCqKL8eW3De1dAniXkXJ81Snd2eTTHJjRgDzWRxFwawbsBdwx64tO4apWE1R6rM6oTHZXKAGi7X64HQN6p0GrQkhDsj8U8uNjDrHpNoGo0iKsdkx4JOFUUZvBVrUHCGqIGeqrvIm9A&gsessionid=gPMadVOn4Bskb2LY9wWJge4wEt4K_siHEEbQheYg4mmq1NOh2YV9Pw)  
  <sub>StockTitan, 2 hours ago</sub>  
  Freedom and Flex rewards apply to up to $1500 in combined grocery and select streaming purchases, excluding Walmart and Target. Activate by March 14.
- [JPMorgan Stock Into PPI Today: Can JPM Hold $290.94 After a 2.9% Drop?](https://www.google.com/goto?url=CAES4AEBxCJF16aHR7ugB6Uy4JYtU1lxLERSUjLvl_m0Tiokyd7f6I0lnsh_bz7z52h4i3ZWonzQBvdEOT4sxK7NBCAGC7XowvxIm2ztKO0f9BGFj6l005zvn_IY8iUchVbLlDVQN4JHUvDKkInsL3u_267TP7lTslnEobuwTpqN6q2HZZ0Ik9cJ90_YdVQW9dt8h5HyGOt6BS-BeqQ8b_TpZFIdTtiKUvt2RnFvWIOQrxXjLOW1FlqXEj7zkm-yEkgPxmw6qnBZYMsK5g98hw5UnrrZQ7YBzzMl0_WZP4a6qVukoA&gsessionid=gPMadVOn4Bskb2LY9wWJge4wEt4K_siHEEbQheYg4mmq1NOh2YV9Pw)  
  <sub>TradingKey, 6 hours ago</sub>  
  JPMorgan fell 2.91% to $294.09 as banks slid on rate worries. November PPI is due at 13:30 GMT. Three PPI outcomes and JPM's $290.94 support.
- [Dow's Rebound Fails as JPMorgan, Goldman Sachs Slump: Stock Market Today](https://www.google.com/goto?url=CAESrAEBxCJF11X13maYMjFJbVsJ2i_TfbEyBvvLRdlIhCPNW0aFB78dl7ea3JgFPbmvQs3pBt0T26Or_GE8U_D-G3_psUXsZvoFJPCv6mAPk05ea0-awFWuQ9cIwOAMBv7EeJlAfef2xEHFeHEDZZdhUM8E4TdSsIJa42a7eHNBo3YTWuDU4dBiHO_yh55ttexCHGjRWYlsAg5H2V9gei3aRMyoNKuEQfEzEl1QYdyt&gsessionid=gPMadVOn4Bskb2LY9wWJge4wEt4K_siHEEbQheYg4mmq1NOh2YV9Pw)  
  <sub>Kiplinger, 18 hours ago</sub>  
  Financial stocks dragged on the broader market today, while Anthropic outperformed tech stocks thanks to several new Buy ratings.
- [Why is JPMorgan Chase stock sliding today?](https://www.google.com/goto?url=CAESowEBxCJF1z73SYDjtcRRHenG-RvHFfVrpH8GBZQg8j-xOdbJYZSS2s2kNv3ff230FnHHhivpnNvZwU__PCzpxhlfcEO71mXsqG3MYRuIbZnbMaGzQCtx8ES4w8E8uaZHHurG1LZlFNEcssK53n36sjy3LJpDDgNekk9i1BHCrOJ6VAzzD3mxPk_qaOLuznNivY-q8geZ0Izw-gtTWVW4-YQpKKxM&gsessionid=gPMadVOn4Bskb2LY9wWJge4wEt4K_siHEEbQheYg4mmq1NOh2YV9Pw)  
  <sub>Investing.com, 21 hours ago</sub>  
  Investing.com -- JPMorgan Chase stock is falling 3.0% in mid-day trading to reach $293.82, as the broader banking sector continues to absorb the Federal...
- [JPM Updates 2027 High Conviction Top 10 CN Stock Picks by Adding HONGFA and Removing CCB](https://www.google.com/goto?url=CAESiwEBxCJF10u5yGmsmJIQxXu4tAogFOylTJ97sFGlb-d97eINjMfeG_hbpAQ8TGCVlZkOS5TnP7DOSyP0E5-VtzgFy-ypIX6A3-gfW1aaq6WVIaW6TfbOrrC7UUtb9J3S2GQlSC-vpgInaePrOxHyvpwLgVm4SR-bziWQgAkX-_QEK410E6QeXjJuEKZJ&gsessionid=gPMadVOn4Bskb2LY9wWJge4wEt4K_siHEEbQheYg4mmq1NOh2YV9Pw)  
  <sub>AAstocks, 10 hours ago</sub>  
  Looking ahead to 2027, JPMorgan updated its High Conviction Top 10 China stock picks by adding HONGFA (600885.SH) to replace CCB (00939.HK). In its le...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 291.65 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 314.97 (-7.4%), 50d 328.40 (-11.2%), 200d 325.69 (-10.4%); 50d above 200d
Momentum: RSI(14) 24.2 | MACD -9.178 vs signal -6.744 (histogram -2.434)
Returns: 1d -0.8% | 5d -6.4% | 1m -15.8% | 3m -16.4%
52-week range: 282.84 - 365.18 (now 10.7% of the way up)
Volatility: ATR(14) 7.49 (2.6% of price) | annualised 20d 23.2%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 774.52B
Valuation: trailing P/E 12.23 | forward P/E 11.36 | P/B 2.20 | PEG n/a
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
Price target: mean 372.92 (+27.9% vs last close), range 312.00 - 425.00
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

- [Eli Lilly Just Announced a $30 Billion Buyback and a Dividend Increase. Don’t Rush to Buy LLY Stock, Though.](https://www.barchart.com/story/news/9281730/eli-lilly-just-announced-a-30-billion-buyback-and-a-dividend-increase-dont-rush-to-buy-lly-stock-though)  
  <sub>Barchart.com, 14 hours ago</sub>  
  Eli Lilly (LLY) had a big day on Dec. 7, sharing news on both its obesity drugs and its payouts to shareholders. For one, retatrutide, the company's...
- [LLY Dec 2026 1465.000 call (LLY261218C01465000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/LLY261218C01465000/)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Find the latest LLY Dec 2026 1465.000 call (LLY261218C01465000) stock quote, history, news and other vital information to help you with your stock trading...
- [LLY Jan 2029 890.000 call (LLY290119C00890000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXf2SS9uEKNWCb3xaT-Cs4u96AAf7ro9_Y1W7qBNndMItMcHyxXW5uXqIYIdQJwq_CqotfiafYDde_3TyvuK9-HnwUlYxahUC230S6ZxT2_24WzQRh_MtzuKQB-i9p81m-TFEysXKPs58ZRsF-&gsessionid=UkFXUr5Hgdyg4PLSRnWZmSElqXArdaHa9ulWOoxEhH-989anNkQnlQ)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Find the latest LLY Jan 2029 890.000 call (LLY290119C00890000) stock quote, history, news and other vital information to help you with your stock trading...
- [LLY Jan 2027 1330.000 put (LLY270122P01330000) interactive stock chart – Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXX6radyskHDuYqyKypo-1d4lQKPyTUURZrSSH7gH7Vp6YW2H5zo308fT6CcdYwLbCSG4G5i31DT-CJeTt4TzFbIn4kLL9IhTVyMIbW8PFIhiBKtjfwnkew7sSQVHBjlZ-s2fEYzIYi_xrz9ZkdwRnyGEnK&gsessionid=UkFXUr5Hgdyg4PLSRnWZmSElqXArdaHa9ulWOoxEhH-989anNkQnlQ)  
  <sub>Yahoo Finance Singapore, 8 hours ago</sub>  
  Interactive chart for LLY Jan 2027 1330.000 put (LLY270122P01330000) – analyse all of the data with a huge range of indicators.
- [LLY Jan 2029 2020.000 call (LLY290119C02020000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXX272v8vAXPb1ilvj_W_oYZb6XgPxtTnKzKd534xv6BUMjqFkll1KAsZebP0ymTuTCjWzpAWRS6BpYJDRPebdizIJeCXezbkmfn1OBRZPX1npJiCL81EwM1X4TLy_gMBzgPNarDsBrziGtLrAjlU_oHy0t&gsessionid=UkFXUr5Hgdyg4PLSRnWZmSElqXArdaHa9ulWOoxEhH-989anNkQnlQ)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Interactive chart for LLY Jan 2029 2020.000 call (LLY290119C02020000) – analyse all of the data with a huge range of indicators.
- [LLY Dec 2026 1402.500 call (LLY261218C01402500) interactive stock chart – Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXsgJgI__CQaoampZyECsgi-K4rXBuYW_4Oh4gGEW-Wc9qHQrgpiwfXlbziyPouNXwUoL0w5KXbl76h9XrIIt26OL6h4-lS-HsWFucsi8tb5-swzLbIwbqPEB4d3JrUw-4GI9hBnVF_iVaByn-dq_Fyx05&gsessionid=UkFXUr5Hgdyg4PLSRnWZmSElqXArdaHa9ulWOoxEhH-989anNkQnlQ)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  Interactive chart for LLY Dec 2026 1402.500 call (LLY261218C01402500) – analyse all of the data with a huge range of indicators.
- [LLY Dec 2026 930.000 put (LLY261218P00930000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXWWSCohLzHzI-jhuKuAd_zG5IbiDo0IfpBeq7ALSqad71Opql3ljAXpQ4dx_lZrRw0RKqCmJqZZb794mTOmmABf_IlGFGVI6UUc2LM6h1iayDOAvKSolYpYgUdwJFcvzJLIPXIs-vQmZlqN4y&gsessionid=UkFXUr5Hgdyg4PLSRnWZmSElqXArdaHa9ulWOoxEhH-989anNkQnlQ)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Find the latest LLY Dec 2026 930.000 put (LLY261218P00930000) stock quote, history, news and other vital information to help you with your stock trading and...
- [LLY Dec 2026 950.000 put (LLY261218P00950000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXmKEUq-hkm1PhV8qg-QwFiDPZKExO3-fuMfV8TARkOlp58DKGGjMi1l4-exQfuvH_yKHVEJQLPXOEalwemmKWl8NsCRdz7vzKSgwf2_rdVkm1hzH_rZULQhQ7mBqdTPagJFLRTJFnYtUSTpED&gsessionid=UkFXUr5Hgdyg4PLSRnWZmSElqXArdaHa9ulWOoxEhH-989anNkQnlQ)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Find the latest LLY Dec 2026 950.000 put (LLY261218P00950000) stock quote, history, news and other vital information to help you with your stock trading and...
- [LLY Dec 2026 1430.000 call (LLY261218C01430000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXqukuUamUY9bKvEWThecEDTnxjaH7lgUWVKKf1wIci0IA-Oy5qrkoprsbXmwBDyFjD6gpa8KUq2JsxCAcdG08Pp0JatS2qGW1sYiK9436KzpyadjeZqUQItl1GUJ9vwG5HclwXTN3yAlqXVzI&gsessionid=UkFXUr5Hgdyg4PLSRnWZmSElqXArdaHa9ulWOoxEhH-989anNkQnlQ)  
  <sub>Yahoo Finance Singapore, 14 hours ago</sub>  
  Find the latest LLY Dec 2026 1430.000 call (LLY261218C01430000) stock quote, history, news and other vital information to help you with your stock trading...
- [LLY Dec 2026 1485.000 call (LLY261218C01485000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXFevIaT6Vqhr3tcSLN0O8M6mkd0wKuWtVvptvAuSk3E4zE-EauFcsNoaHzo-5eeSTKaCpTN-c7TPRU0ac2WI-fOqgU8TnqrIFORRiVb9tUGr8j3LdTVswgQb6g-lHEr1N8NFjp8tGjpsgqUyB&gsessionid=UkFXUr5Hgdyg4PLSRnWZmSElqXArdaHa9ulWOoxEhH-989anNkQnlQ)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Find the latest LLY Dec 2026 1485.000 call (LLY261218C01485000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,351.95 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 1,388.53 (-2.6%), 50d 1,341.78 (+0.8%), 200d 1,146.61 (+17.9%); 50d above 200d
Momentum: RSI(14) 44.4 | MACD 6.142 vs signal 16.127 (histogram -9.985)
Returns: 1d -0.8% | 5d -5.1% | 1m -6.3% | 3m +18.8%
52-week range: 851.21 - 1,443.50 (now 84.5% of the way up)
Volatility: ATR(14) 36.51 (2.7% of price) | annualised 20d 25.4%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.20T
Valuation: trailing P/E 43.87 | forward P/E 26.48 | P/B 29.91 | PEG n/a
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
Price target: mean 1,528.23 (+13.0% vs last close), range 960.00 - 1,795.00
Recent rating changes:
  - 2026-11-09 Jefferies: main, Buy -> Buy
  - 2026-11-02 Cantor Fitzgerald: main, Overweight -> Overweight
  - 2026-10-31 UBS: main, Buy -> Buy
  - 2026-10-30 JP Morgan: main, Overweight -> Overweight
  - 2026-10-30 Citigroup: main, Buy -> Buy
  - 2026-10-30 Scotiabank: main, Sector Outperform -> Sector Outperform
Institutional ownership: 85.8%
Largest holders: Lilly Endowment, Inc (9.6%), Blackrock Inc. (7.2%), Vanguard Capital Management LLC (5.7%), PNC Financial Services Group, Inc. (5.5%), State Street Corporation (3.9%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 40,763 shares in 44 transaction(s) | sold 294,887 shares in 7
Net: -254,124 shares (-12.8% of insider holdings) | insiders hold 1,728,045 shares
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

- [MercadoLibre, Inc. (MELI) stock price, news, quote and history](https://au.finance.yahoo.com/quote/MELI/latest-news/)  
  <sub>Yahoo Finance Australia, 10 hours ago</sub>  
  MercadoLibre, Inc. (MELI).
- [MercadoLibre Stock Forecast 2028 | The Customer Who Pays in Full](https://northwiseproject.com/research/meli-stock-forecast-2028)  
  <sub>Northwise, 19 hours ago</sub>  
  Explore MercadoLibre's 2028 forecast through Mercado Pago's card business, funding costs, loan losses and the earnings from repeat shoppers.
- [MercadoLibre (MELI) Stock May Be Above Fair Value Despite Brazil Tax Threat](https://www.google.com/goto?url=CAESnQEBxCJF17gWu5zm3QiIn7dftJsgHCqg2BSWgPnLKr7z2kYkVLXRNoFbNoX6tmFs_Rx6yQGzyD6qgeWC0WQUVxTwTJqE4KD5KQ9_CsArg6esgo1MZwjbWyx-mAH7KKVxRSWhw54OfkAbFecv19l4F3nXbekbaKJoVKKbRkOpe-adBajbLXpqRwBwM0gYo3Hbntt_-mU-NVmCem71xi_a&gsessionid=0Kpe0VcYfGwsHF9aMPDXt8hdIDhbjQBSxlo4UfUNQTfhXpWTIKGh4g)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  MercadoLibre has had a rough stretch on the market recently, and that slump puts fresh focus on whether the current share price lines up with what the...
- [Is MercadoLibre (MELI) Spending Its Way to a Stronger Next Five Years?](https://www.google.com/goto?url=CAESowEBxCJF12wQbE1Wj41rzfdQCutL1rjDve4MyV1MnP9-BoaVRmZySaC3bVqQjEEONu2uDKXT4WM4QTKOuTFVprkRlozo_zChGE3Izqjk5elLTj7plkLGezEJMPMXdGwJD8GpB0dMmva53bx6mDbJnMnDJDaaYpjqmzS0xoK0LZ-JiHlfrQXSsM5YknZyer5T1_ONczz46pN3TrVCzv7VU_xhA-dV&gsessionid=0Kpe0VcYfGwsHF9aMPDXt8hdIDhbjQBSxlo4UfUNQTfhXpWTIKGh4g)  
  <sub>Yahoo Finance, 13 hours ago</sub>  
  MercadoLibre, Inc. (NASDAQ:MELI) rounds out our list of the 10 Best Blue Chip Stocks to Buy for Next 5 Years at No. 10. Five years is long enough for a good...
- [From Double the Revenue to One Dollar of Earnings: What a $5 Million Bet Is For](https://www.google.com/goto?url=CAESqgEBxCJF1wO93VdGzLO0dqm8ek9QngvQ0m4Dt__oI0f3Yt3fcjZ0f4i--55s3OvVbsuFYzh7KuHPoZ3Nd5Dhu0xPjLPKEsE5YwizG6iHx4g8uKz5ZOglPXGDFoEqJz2NeRhL0VlnSr3ue_CvbbOFv2BrMA8Un7vPji8i5GhbE1WlRm1yhRHu9p70qaI2TBiwjma5mJP9BCpgNuUNsYkvtxweacUjfokemkwTPw&gsessionid=0Kpe0VcYfGwsHF9aMPDXt8hdIDhbjQBSxlo4UfUNQTfhXpWTIKGh4g)  
  <sub>Quantisnow, 11 hours ago</sub>  
  Watchlist note by Tariq Rahman on the Quantisnow analyst desk.
- [MercadoLibre (MELI) Grew Revenue 45%. So Why Did Margins Fall?](https://www.google.com/goto?url=CAESnQEBxCJF19RG5_tkP07cu5XjsvMAdqn-WKuCRCmcR-IauiB6z8SUVflz9QeElzV7aB6cJePs0L3jj9WHSRcNsGIYUeGxBlqeDr5bIhJlF1EkfCjpGq3fgrg4oWFXtFQqvSPmh5KcKIDnyqXle9d0233AZtXuigXvqjHrTrwADG5DIeiYl97HpVeEcaWRDif6e9_XY_N77YlZCGWPsnKF&gsessionid=0Kpe0VcYfGwsHF9aMPDXt8hdIDhbjQBSxlo4UfUNQTfhXpWTIKGh4g)  
  <sub>Yahoo Finance, 13 hours ago</sub>  
  We recently published 10 Best Non-AI Stocks to Buy and Hold for Next 5 Years, and MercadoLibre, Inc. (NASDAQ:MELI) ranked 6th on that list.
- [MercadoLibre (NASDAQ:MELI) Notches Big Fintech Wins As Its Margin Debate Rages](https://www.google.com/goto?url=CAESsAEBxCJF1zL0WJwteFcE63lMgKw6B8VCoKPJrHBq2aq6gJ8VgTf4IzDilZJsKAdPSRKN2XMhigqAFxB0_xmFUDfsIKbIp3wHPtu5cgBc3iR2qxKKi0wRW2AEpZzNvcNKWSJM6NMknjmq_2lDaunVNtDZ0PCpowUY4m2BSOktcoek4rqC3ewAanHsAOuJ-83hsbv0Xn3s6I1TnB6blT0pX5eg-O4f6Fy7YYOabAMT9VuyRA&gsessionid=0Kpe0VcYfGwsHF9aMPDXt8hdIDhbjQBSxlo4UfUNQTfhXpWTIKGh4g)  
  <sub>Kalkine Media, 22 hours ago</sub>  
  Highlights. Mercado Pago won final approval for a banking license. A stablecoin-backed global card is rolling out. Margin worries weigh on the stock.
- [MELI Dec 2026 1730.000 call (MELI261231C01730000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX6Af847ThV07xYUJNI0Br3DF4-Jdbwa374CA4AC-rsGY4P4IeNM1d0vl6YEWsAK-r6hDNkfvGgJ_YmeQb0w7lhCwKjwZRJqtBFhM257CucX30vhmylGbv7qa2HsqIe9EcEe7TC6hmFhXJZl8ynMOcM-_cFg&gsessionid=0Kpe0VcYfGwsHF9aMPDXt8hdIDhbjQBSxlo4UfUNQTfhXpWTIKGh4g)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1730.000 call (MELI261231C01730000) – analyse all of the data with a huge range of indicators.
- [Is MercadoLibre (MELI) A Bargain On Revenue Growth And Mago Momentum?](https://www.google.com/goto?url=CAESpAEBxCJF19abaT2D-EMagIq6vprHOK7h7qYYS4ovFk1t-udcwjudJS8TU64X55R46ouY6AkXenPK6xJAvPe2lbwUPn_deka5us_IgfJS07H2mTbsUzeirSJsREmh4Zo-y1nLl6-MxpZahovaSG-TwJ6-FsVMVVHwgIp0iXk0unZz-f_L0P5nvhlyqGwz939hlCMgHl7WjpM6eUgIkfpIloBf399kSQ&gsessionid=0Kpe0VcYfGwsHF9aMPDXt8hdIDhbjQBSxlo4UfUNQTfhXpWTIKGh4g)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  Why MercadoLibre Stock Is Back in Focus Now MercadoLibre (MELI) is back on investor radars after fresh updates on its revenue performance, market share in...
- [MELI Dec 2026 1495.000 call (MELI261218C01495000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXkIwXCaSHWYHqUICuZUoJRbTP_wPtlt68MTphl3JHNVvCAXTyIiMKeij-WpIxN_366hO6kuBCmIlj6pBZCse0msJ4UDsaSkhY1OLZ2edRkbe1rr0NV2LsYfL-_0sXmM0GYZ3leZHkbMQvZkmkB5wkCBdY-A&gsessionid=0Kpe0VcYfGwsHF9aMPDXt8hdIDhbjQBSxlo4UfUNQTfhXpWTIKGh4g)  
  <sub>Yahoo Finance Australia, 6 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1495.000 call (MELI261218C01495000) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,432.21 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 1,458.99 (-1.8%), 50d 1,611.09 (-11.1%), 200d 1,730.20 (-17.2%); 50d below 200d
Momentum: RSI(14) 40.5 | MACD -39.477 vs signal -43.676 (histogram 4.198)
Returns: 1d +0.6% | 5d -3.2% | 1m -4.0% | 3m -22.1%
52-week range: 1,355.00 - 2,295.00 (now 8.2% of the way up)
Volatility: ATR(14) 52.74 (3.7% of price) | annualised 20d 38.0%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 72.59B
Valuation: trailing P/E 38.09 | forward P/E 27.03 | P/B 8.85 | PEG n/a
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
Price target: mean 2,129.68 (+48.7% vs last close), range 1,600.00 - 2,700.00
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

- [How to Play MSFT Stock as Microsoft Faces a Perfect Storm](https://www.barchart.com/story/news/9287000/how-to-play-msft-stock-as-microsoft-faces-a-perfect-storm)  
  <sub>Barchart.com, 3 hours ago</sub>  
  Microsoft is facing a perfect storm and has fallen below $450. Should you buy the dip now?
- [Microsoft rises as JPMorgan adds to Analyst Focus List (MSFT)](https://seekingalpha.com/news/4682513-microsoft-rises-as-jpmorgan-adds-to-analyst-focus-list)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Microsoft shares rise 1.3% premarket after J.P. Morgan adds it to its Analyst Focus List, citing a forward P/E drop from 27x to 21x.
- [Microsoft (NASDAQ:MSFT) Dividend Quality Beats Headline Yield for Dividend Investors](https://www.google.com/goto?url=CAESwgEBxCJF1--Ts4TNk9UEIED2kg9lbVaPlxVeRi9NIojr2NUCaAK4ZmvJfE3KMoBocgxhaK5ACt5GxPqQgmC1kGyGlMlZlHorR5MgaX8DxXb_4xI1yhy9RCVToelL3ySe-lc6tgaudASnkZZGw_eUMCRFyIQj4XAj6QfgThb1DTO89aGSs1aLdkBT3sEUNbIdmFfxa1s0SxymEHhcVpW_Bx4Hd5xSVkkDgZ8ERDrpO55K93s6jqUHNs0vl1RB-fYNYHxrWg&gsessionid=XWaMN4pBFMqDWFmDlUVBLcu4WJCfKC_pY0tldtWY9gZGBSKHoMXk8w)  
  <sub>ChartMill, 4 hours ago</sub>  
  Microsoft (MSFT) passes ChartMill's Best Dividend Stocks screen with strong profitability, health, and durable dividend growth despite a low yield.
- [Microsoft Stock Just Fell 20% From Its Record High for the 15th Time Since 1986. History Says What Came Next.](https://www.google.com/goto?url=CAES0gEBxCJF19KorB2WhpDl_r-6JLdhQtXTGEVHy8EHvs8rVLgEep1olbc2Vf-_oszQqFtxB5YkOrpDeCNJrF2m8ixRS1rsaV3-ftrubjjPHRSwACXaYM7CmZ2iQULSsI-K7wZ6pbFQj7B74uFJHghEm_hGfs8Fui_bZDia6cWnM6pcKzL4WtaiOcvVLhEmmoL9FD3ATiYldCyXdfxCg3sBci8bFU2Il-gIj0EbWs1AMz8G2-tPeaIVFnWLWhq5lOikDgvJzrGLTDlxeiK_Lbb5ZaGdj-c&gsessionid=XWaMN4pBFMqDWFmDlUVBLcu4WJCfKC_pY0tldtWY9gZGBSKHoMXk8w)  
  <sub>The Motley Fool, 10 hours ago</sub>  
  The software giant's best rebounds came before 2000, and its last three drops this size went very differently.
- [MSFT Dec 2026 335.000 put (MSFT261214P00335000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX95nBH3mOcpqQhz9q60sEd-36JTWo3seEMDJwMZqoZrA4p96JVFPHCVrVI175FJURr7DINKDRWvWVRC9qjm_HR6tYwkuNzm8Eb_F_2yocyKBguY5Jrq3zvKbMQ_Tx5lbusRUDRSaV24oxfdpoN3Q&gsessionid=XWaMN4pBFMqDWFmDlUVBLcu4WJCfKC_pY0tldtWY9gZGBSKHoMXk8w)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Find the latest MSFT Dec 2026 335.000 put (MSFT261214P00335000) stock quote, history, news and other vital information to help you with your stock trading...
- [Microsoft (MSFT) Added to J.P. Morgan Focus List; Shares Rise Premarket](https://www.google.com/goto?url=CAESpQEBxCJF10tuepfBZ0_PLUK2wx8x2SPZhHY9m6I6rpyOUAAc4uTBNbFrsSuQNZQGfi9_qcg3Mnj5B97evxaMcVm00lI4-8ydqM5iPkIYlbCu2r-9uEOzAY78_2bp0BWbDAghjMf2Za3O8YmGQRYdXA7OFqGutTbNhztxxp0ipyKE3XberEK-Pzj7v6u-_T20lDuHyCkLjiAkxm39iCw5KYKSVHYa2sc&gsessionid=XWaMN4pBFMqDWFmDlUVBLcu4WJCfKC_pY0tldtWY9gZGBSKHoMXk8w)  
  <sub>GuruFocus, 34 minutes ago</sub>  
  Microsoft (MSFT) shares climbed 1.3% in premarket trading after J.P. Morgan added the company to its Analyst Focus List as a growth pick.
- [Microsoft Stock (MSFT) Falls 2.7% After Azure Outages (Dec 14)](https://www.google.com/goto?url=CAESigEBxCJF16qY1xVYnwLsIdQF2bjayO08HmqyMhD_TU5J1q0iOnyAraqQDz89H9V1F9cIfW1u3g-8VBB2D_aS_g68tCYZItR7PUx6Eqk-RmoLd1KuxoHNXnt3_-n7_9A8xrjCGXC4-_U4Yhyci4eOOqydX_zGtmWfj-hCmCn7Pzp7OG2VPVGy9Y5tfPg&gsessionid=XWaMN4pBFMqDWFmDlUVBLcu4WJCfKC_pY0tldtWY9gZGBSKHoMXk8w)  
  <sub>Gotrade, 12 hours ago</sub>  
  Microsoft stock (MSFT) closed at $428.19 on Dec 14, down 2.66%, after an Azure storage outage. What drove the drop and the risks to watch.
- [Warren Buffett’s Wife Could Own Nearly 11 Times More Of NVDA, AAPL And MSFT Than Berkshire Through One Index Fund](https://www.google.com/goto?url=CAES6gEBxCJF1wLO1j3EV5Cgq1-Pd-Q0q3b36rzd6lcGHs8fEQj1yqE0ItnzpNGfdIR8f9Cdc8abgIgyLfcXyPbA_r_9-I6P-sxe5MODcUg4VajPCvfdQh-WSyDnqY8wv9WLIBqoloaHQmIRyCOxTnzT9EpOo9y3qIF-I9oefvb9Tu1MqM3C-_yxNDD9bwfiNK6cztoPT1UYJG-GpaTnGbLs20hgB8Yx8zN6PMpxGaui1qHu5i3XUBSMVArfF1c7PhhFu-dnROWxJQ0ZQCwdBtsgNzdN8u6zAxywg1beaymfTMw0tDNxE-lTMyzC91w&gsessionid=XWaMN4pBFMqDWFmDlUVBLcu4WJCfKC_pY0tldtWY9gZGBSKHoMXk8w)  
  <sub>TradingView, 8 hours ago</sub>  
  Warren Buffett spent six decades building Berkshire Hathaway into one of the world's most successful investment companies by picking individual stocks.
- [Why is Microsoft stock rising in premarket trading on Tuesday?](https://www.google.com/goto?url=CAESoAEBxCJF14QEOlDKFYERhL-zEbR1D-ObgcHJRkwDjSZviNU8kT5usuf_vKu_h4vceGIXfCXPN9QDMatZP3RRfrY1GQF1P9z5V4bt7zaFLkYgs2NXh2UN8srU-LN-8zMR6JSZ8zI9-8oY11ip6f8Jo0BtHM_X5xCBD1fjTLoncf3_UNyq5Dplkx8T5-kwM-Xj1dbyujNDHu6_XoZGj90Kl10_&gsessionid=XWaMN4pBFMqDWFmDlUVBLcu4WJCfKC_pY0tldtWY9gZGBSKHoMXk8w)  
  <sub>Invezz, 9 minutes ago</sub>  
  Microsoft MSFT shares rose in premarket trading on Tuesday after JPMorgan added the technology company to its Analyst Focus List as a growth strategy pick,...
- [JPMorgan Adds Microsoft (MSFT) to Focus List, Sees Buying Opportunity](https://www.google.com/goto?url=CAESpQEBxCJF11IfyUwUYUoKq9CMfVUkNuruMdsESiCpUhnAlPdOly44FZYoi0D9Af4V7r6LSyUCeiF1UGo1yqH4jcCmRlWAKQ_-TS8evZ63Jq0KczSBizAWNT376qMuSl-jrs52g6VzqRvDo4ZnE8FVSeH7T5oc06dsX-EhJLY8ntIa00bmtXceXpuyHF8ZZtI8V6rfzxTKt49tOiLCt8IjCsYam70U0Ts&gsessionid=XWaMN4pBFMqDWFmDlUVBLcu4WJCfKC_pY0tldtWY9gZGBSKHoMXk8w)  
  <sub>GuruFocus, 1 hour ago</sub>  
  JPMorgan added Microsoft (MSFT) to its analyst focus list, arguing that the stock presents an opportunity after a recent pullback that has.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 432.54 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 473.03 (-8.6%), 50d 507.40 (-14.8%), 200d 448.98 (-3.7%); 50d above 200d
Momentum: RSI(14) 31.4 | MACD -20.717 vs signal -16.678 (histogram -4.040)
Returns: 1d +1.0% | 5d -9.3% | 1m -17.4% | 3m -11.8%
52-week range: 352.83 - 555.80 (now 39.3% of the way up)
Volatility: ATR(14) 15.32 (3.5% of price) | annualised 20d 34.1%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.22T
Valuation: trailing P/E 22.60 | forward P/E 17.87 | P/B 6.83 | PEG n/a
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
Price target: mean 636.55 (+47.2% vs last close), range 440.00 - 870.00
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
Last 180 days: bought 518,297 shares in 16 transaction(s) | sold 238,192 shares in 8
Net: +280,105 shares (+3.4% of insider holdings) | insiders hold 8,614,385 shares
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

- [What Is Going On With NVIDIA Stock on Tuesday?](https://www.benzinga.com/markets/tech/26/12/64155673/what-is-going-on-with-nvidia-stock-on-tuesday-3)  
  <sub>Benzinga, 1 hour ago</sub>  
  NVIDIA stock (NVDA) ticks up in premarket trading after losing nearly half its value, as investors weigh export restrictions, leadership scrutiny,...
- [Prediction: Nvidia Stock Could Go Parabolic in 2027, but It Has Nothing to Do With Artificial Intelligence (AI). (Hint: Watch This Other Metric Instead)](https://finance.yahoo.com/markets/stocks/articles/prediction-nvidia-stock-could-parabolic-042002047.html)  
  <sub>Yahoo Finance, 10 hours ago</sub>  
  Over the last several years, Nvidia (NASDAQ:NVDA) has become the poster child of the artificial intelligence (AI) revolution. While demand for the company's...
- [This Is the Price at Which Nvidia Becomes a No-Brainer Buy](https://www.google.com/goto?url=CAESnAEBxCJF1_XGrkbWnI7-2AOPK5zaRG0Ush--rygTZ0ydJEJVIMYKRJ5eRRxA36MQAxNRbola3n3IOnRCSdHLryFxqfSuCR_vwno9wUyjq8Rr8QPKZ8IAOFo5dTGk3v6BcZW5H3xCLb-XbSGt9pQNX7tnOmgDlGPx0tlKeR8ePOWZOhGVQp2ONc1ON-JrI6nxqX9Qp53Eq6iCwgRGygg&gsessionid=MFulxVPGz24FBDuu7fUrb4u38XoXGb7vVOoG0zFjM8IFYwoa-x25jw)  
  <sub>The Motley Fool, 3 hours ago</sub>  
  Nvidia is growing like a rocket but trading like a car with a glowing check engine light, and I think there's one price where the repair bill stops...
- [Nvidia Stock Breaks Its November Low: Is $115.23 Next for NVDA?](https://www.google.com/goto?url=CAEStAEBxCJF17MG6-t08oIt21jsbX0LwRnjVUVGcBBvPOflS9_LcXcngXITZT3nVnzprCikmfu_mOqRV_EP41PCLM70CJImCJGXFphW20inhGvTJIhT9FTvuv4J1ER0tcs34Qioy2O9Jm9gnngyeA5_Cd4zG2U8zeOEeQWR5FzWdstfIPtLU4D_e49UglF4W3z4R4SUlwuJXH8PhPwwux79_jPDQZ5zIUuH2gXDrWT8AWTjnbfQWm8&gsessionid=MFulxVPGz24FBDuu7fUrb4u38XoXGb7vVOoG0zFjM8IFYwoa-x25jw)  
  <sub>NewsBreak: Local News & Alerts, 2 hours ago</sub>  
  TradingKey - Nvidia (NASDAQ: NVDA ) closed at $123.62 on Monday, December 14, down 3.07%, and that is its lowest close since May 12, 2025. It is also the f.
- [Nvidia Stock’s Next Big Catalyst Is in Washington, Not Wall Street](https://www.google.com/goto?url=CAESiQEBxCJF16kmJnv8xdl0qbTjRdi6TO22lBNVknswIDyV62dnNJMXJhtfS4bQj18W_5GyVE608PZW_snWmAIW7-hjx0CDPjfIS8oAtIf5cFW1W6yUlb8E2ViJe1a1uZbOdIA0D9VX3_NwN_SbRnZhXvH_mjyZa2vBHVrd9P1P3iQpe6XBqyXHHne-OQ&gsessionid=MFulxVPGz24FBDuu7fUrb4u38XoXGb7vVOoG0zFjM8IFYwoa-x25jw)  
  <sub>Barron's, 20 hours ago</sub>  
  Nvidia stock has steadied but testimony by Commerce Secretary Howard Lutnick represents a new test.
- [Nvidia Stock Hits New Lows Amid 30% Drop In 2026; Is Nvidia A Buy Now?](https://www.google.com/goto?url=CAEShgEBxCJF14D0pYeQfrxkrNY7g_jj6AzBfZE1-_nE5GHB4_XInGNdwVeDLia75KP8Wi-3OEmCpX5vk3QUkfa-37GL8y1fb8DaiThHC1srXyTauVPsAnK3e-hM7zz665zPAXke6yvBe2vK8z_MN-hdzTJebNZWJiDquKfF1KKMXkpt6TM2EUtM7w&gsessionid=MFulxVPGz24FBDuu7fUrb4u38XoXGb7vVOoG0zFjM8IFYwoa-x25jw)  
  <sub>Investor's Business Daily, 19 hours ago</sub>  
  Nvidia (NVDA) hit a new intraday low for the year last week, even after the chip titan filed its delayed quarterly financial report. The stock is on track...
- [Will Nvidia Stock Rebound in 2027 After Getting Crushed? Here’s What History Says.](https://www.google.com/goto?url=CAESpwEBxCJF1zZihXFNXnp-3rPasOs_x8lx5Cr-RGX-L5yGYX8Lc0fiBJdRUFyoZbEj_Lh0iK2ja_sozSXlxXF0Qa1T2Fs1lX6k0uYZaqkadZ_zk-yCuNGwL1f9q4LZOw0lrKmu_ELMPE_Lf_XGWz5XA742gzT7Y36mru4XooIdJV8KmnqBDZnvCYzYSaVEb_tFg54xLRqshoNgePqe0EiQj5BrTUTTDjlJGA&gsessionid=MFulxVPGz24FBDuu7fUrb4u38XoXGb7vVOoG0zFjM8IFYwoa-x25jw)  
  <sub>Nasdaq, 5 hours ago</sub>  
  Nvidia stock has fallen amid turmoil linked to chief Jensen Huang. Huang was involved in a relationship with a woman U.S. intelligence has called a spy,...
- [Cathie Wood’s ARK Invest Trims NVDA Stock For Second Week, Doubles Down On This Gene-Editing Company](https://www.google.com/goto?url=CAESmAEBxCJF17vwgKem4L7LCNHNaXGxxeBtsyBvYMEmtLSbNXukzXoLpB8A--WM7tQyv1bsKoVtsiWKnaywZpCqYMRFjwZ0I8ejniymURJwVUGfSuHjTxDAAszpdjXEau7BGs6VpLux93PP6c2YHWNmbqYS-QpsoYk5qZGl-0uAwFrvXGzZPwhJ1Vi6UeEKjHkRQND9mWl_RrMGHA&gsessionid=MFulxVPGz24FBDuu7fUrb4u38XoXGb7vVOoG0zFjM8IFYwoa-x25jw)  
  <sub>Yahoo Finance, 11 hours ago</sub>  
  ARK Investment Management sold 42518 Nvidia shares worth $5.3 million, while buying 333808 shares in Crispr Therapeutics AG worth $13.2 million on Monday.
- [Nvidia Stock Is Down 46%. Is It a No-Brainer Buy at $127 or a Value Trap?](https://www.google.com/goto?url=CAESkwEBxCJF10he6cyWu8R5HvHlC6SYPJOvDAigNc2zaxdNBfnlbvAeOSZxNotS-lXZ_ZOzoxMO4h9LuzTiqeP8ZsGDZWjkMjm1eHtUKa9gv4Qc4jbGgBBMYvj8WU_ayOD9_gSJCC1Mu_dFcDhSFgjDrpvgEy9sbLOZzRzL3Sua3CgvyMhzNqWbUAbuFXomscBy6qDDVgs&gsessionid=MFulxVPGz24FBDuu7fUrb4u38XoXGb7vVOoG0zFjM8IFYwoa-x25jw)  
  <sub>Nasdaq, 13 hours ago</sub>  
  Key PointsLeadership turmoil, regulatory scrutiny, and corporate governance concerns have fueled a 46% decline in Nvidia stock from its all-time high.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 122.71 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 142.07 (-13.6%), 50d 180.31 (-31.9%), 200d 199.67 (-38.5%); 50d below 200d
Momentum: RSI(14) 30.7 | MACD -15.292 vs signal -15.011 (histogram -0.281)
Returns: 1d -0.7% | 5d -5.5% | 1m -24.6% | 3m -42.6%
52-week range: 122.71 - 239.24 (now 0.0% of the way up)
Volatility: ATR(14) 9.22 (7.5% of price) | annualised 20d 136.4%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 2.95T
Valuation: trailing P/E 13.18 | forward P/E 7.38 | P/B 11.07 | PEG n/a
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
Price target: mean 232.07 (+89.1% vs last close), range 135.00 - 350.00
Recent rating changes:
  - 2026-11-12 Melius Research: down, Buy -> Hold
  - 2026-11-12 DA Davidson: main, Buy -> Buy
  - 2026-11-12 Craig-Hallum: down, Buy -> Hold
  - 2026-11-12 B of A Securities: main, Buy -> Buy
  - 2026-11-12 BMO Capital: main, Outperform -> Outperform
  - 2026-11-12 Baird: reit, Neutral -> Neutral
Institutional ownership: 72.0%
Largest holders: Blackrock Inc. (8.1%), Vanguard Capital Management LLC (6.4%), State Street Corporation (4.3%), FMR, LLC (3.9%), Geode Capital Management, LLC (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 2,636,134 shares in 19 transaction(s) | sold 5,212,639 shares in 8
Net: -2,576,505 shares (-0.3% of insider holdings) | insiders hold 973,199,936 shares
Distinct insiders: 0 buying, 3 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-12-07 DABIRI JOHN O (Director): 439 shares, 56.95K
  - 2026-11-19 TETER TIMOTHY S (General Counsel): 30,000 shares, 4.54M
  - 2026-09-21 TETER TIMOTHY S (General Counsel): 30,460 shares, 6.79M
  - 2026-09-18 STEVENS MARK A (Director): 1,366,000 shares, 300.15M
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

- [NVO Stock Quote Price and Forecast](https://www.cnn.com/markets/stocks/NVO)  
  <sub>CNN, 4 hours ago</sub>  
  Novo Nordisk A/S Sponsored ADR Class B ... NVO is trading near the bottom of its 52-week range and below its 200-day simple moving average. Price change. The...
- [NVO Dec 2026 41.000 put (NVO261218P00041000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/NVO261218P00041000/)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest NVO Dec 2026 41.000 put (NVO261218P00041000) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO: SEC Form 6-K filed by Novo Nordisk A/S](https://www.google.com/goto?url=CAESiwEBxCJF16rME6mcpFcdCGB4Xh2-08JyPwDzJ1NjeX9xMEz9uC_VUHaL8rlozWRtqaQSG3lVa_GRsew__J6jJK4eAfw53pRoPI-MaYzOE1-CIyooH0xGhPoEkG7AvnCn-rWFXr-WoPl1lLggGN_vjDYdD0h3SeKinaCdZkMfmCSXoknyIaDNzIPZNyd0&gsessionid=VgiLh7jjv-PRGD-mkXgRVLkpKbnGkrTPak204J1S7up114XchpWvPQ)  
  <sub>Quantisnow, 3 hours ago</sub>  
  Novo Nordisk bought back 1.1M B shares for about DKK 311M from 8-11 Dec; 48.1M repurchased under the DKK 15B program since Feb. Ask Ellis about this story.
- [Novo Nordisk Buybacks Reach DKK 13.35B as of Dec. 11 | NVO SEC Filing - Form 6-K](https://www.google.com/goto?url=CAESqgEBxCJF17Gjt4VebHUUGog5wC7euYKJLReUxjmALzNiEhvrIDpyygDj8fZ56vSwSIo6PJB1hRE8tzc00XooDPReZPRnfzhTDXkWOyFFbrYhHMqQk3RSsat64nfyxW8KCUF-iMm07r-RPOvg4AA72dKRAnvlx8Vm_qoBFMsPUUZ49TOJFqK72TP2XOY-K5cWVkw15w9NDc0oSnmlyt9PArvZJ1r0Ka3SJ_gnwA&gsessionid=VgiLh7jjv-PRGD-mkXgRVLkpKbnGkrTPak204J1S7up114XchpWvPQ)  
  <sub>StockTitan, 3 hours ago</sub>  
  Novo Nordisk A/S reported that its share repurchase programme initiated May 6, 2026, had accumulated 33,383,000 B shares, with DKK 9,547,602,524 in...
- [Novo Nordisk A/S (NVO) Stock Price Today,Chart & Market Cap 2026](https://www.google.com/goto?url=CAESXAHEIkXXbTPg_zBqhS24XYL3l067Wsr9zbR-_SgxOCKuRhTlitjVbo_ic2umyWL2-942bHDF9ax1lug4cjZKXEh32kGCrj-OyPN-hqZv2CHQFnxKsDWV63v4XFoC&gsessionid=VgiLh7jjv-PRGD-mkXgRVLkpKbnGkrTPak204J1S7up114XchpWvPQ)  
  <sub>KuCoin, 13 hours ago</sub>  
  Profile. NVOUSDT is a leveraged stock-index perpetual contract designed to closely track the real-time spot price performance of Novo Nordisk A/S This is a...
- [3 European Pharma Giants Paying Dividends Backed by Blockbuster Drugs](https://www.google.com/goto?url=CAES1QEBxCJF11n1Hsw2ueujMS5O5IJcEytllDOsmTbQiS1fN77CbqVapbvYytj8dIglQALXoHuwIO2Da10YRKrVinCFoO8b-bX3T86zakrdK0x7Mt-G5Z7uaiuOXYctDNPXU_cN6vMRGsY-9-yr4HEb8wVH-zw-XqjL4G4gc6h3CNsIX-N1KMbkltiuk_v8vMJOAplZHItG9OTpyRye6e-qzJj0QTSqj0reEPJd5EQ43qsH0wUQcS-WJH5_CKc0QSYWAK3WZn87n3QkxSpWjgajrZxDB8SsPBA&gsessionid=VgiLh7jjv-PRGD-mkXgRVLkpKbnGkrTPak204J1S7up114XchpWvPQ)  
  <sub>The Globe and Mail, 22 hours ago</sub>  
  Detailed price information for Novo Nordisk A/S ADR (NVO-N) from The Globe and Mail including charting and trades.
- [Novo Nordisk A/S – Share repurchase programme](https://www.google.com/goto?url=CAEShAEBxCJF1yqYiyaHRTrocyj-S0n8G_m8Cp7AvL_KasD4QoV7IoIBjefAzDumkzJRZLkBBwzdVIxzpv__ZzC0DGnX4Qt4iSZ1UUvFKkAPxPzj_jGbR9sm6ZA-59NPb3zZ917qWdGqODh0PrjssFpa5RZ2xHBgmc2wlhSpPOiOulEjqIgLlCI&gsessionid=VgiLh7jjv-PRGD-mkXgRVLkpKbnGkrTPak204J1S7up114XchpWvPQ)  
  <sub>Nasdaq, 2 hours ago</sub>  
  Novo Nordisk A/S provided an update on its ongoing share repurchase programme, which forms part of an overall initiative of up to DKK 15 billion to be...
- [Novo Nordisk's Hemophilia Drug Cuts Bleeds in Patients Switching From Roche's Hemlibra](https://www.google.com/goto?url=CAEStwEBxCJF10NJhWfNzytFSB7EHIcokpybu_q8uEHXwtUUsbfn5HB8qtH3uV6VVVZjfSjlwdweVs7jXs8cUUj5QiMWU6ZtdcRobUdFTJP_QyPiYP-Nk219UiFvmUntbPTtxyEMJlPS0CFjjHuodN3xVFZX4cVWVrj8sdiiJYe6lY2H6q7GSEUtwCvC2SYJN7W3JHNtKKXFryuA_PHi_XtkQR_KEW7goPIjrJpXF0MkUW6517DAs6QaH4o&gsessionid=VgiLh7jjv-PRGD-mkXgRVLkpKbnGkrTPak204J1S7up114XchpWvPQ)  
  <sub>Benzinga, 4 hours ago</sub>  
  Novo Nordisk A/S (NYSE:NVO) presented multiple clinical analyses at the 2026 American Society of Hematology Annual Meeting on Monday,...
- [Hims & Hers slips as Barclays downgrades questioning durability of growth](https://www.google.com/goto?url=CAEShAEBxCJF17lFigDmDQQ-38dqMZbjwYJr-mPvUWfTuVEx-GeglJCdPNBTsTMDEP35IH0nV_QM4AqL_5kMJBCFlTSBbptS0clDm4hnhorVfDwVkANcWXWNGgg-Hxi1i1usHVDeu4JxUltOMKUGFzgusI6oVep7KcaNsUQxWw1wzNZz_walW4U&gsessionid=VgiLh7jjv-PRGD-mkXgRVLkpKbnGkrTPak204J1S7up114XchpWvPQ)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Shares of Hims & Hers Health (HIMS) fell for the seventh consecutive session on Monday as Barclays downgraded the stock to Equal-Weight from Overweight,...
- [Novo Nordisk secures Dutch injunction against Ceban's unapproved semaglutide spray](https://www.google.com/goto?url=CAESxwEBxCJF13ghwFSBJR6Pwql430E-96zIfxZga5KHNJMYNizl3yQ3CT5tbOyrp7wvvIoY_VcqklhdVRyCmzJt4ZoO2Vll1I9Vx0y7ByUSsOj1i1qeUnoAyGcE0Y-oSZkhYlJ4I7gn2-O0AIjA-Nj-lsXQ-iw6SlRba_oOzr6qZhNSp9JWX3fEPPuCxoLJIeWddJt1hd4-sC34NyROp09VHBDmq81LaGpSKcm0ntXUkCkxkGFDQ6zACiduaFn2u9VCsMLqxS-Deil8&gsessionid=VgiLh7jjv-PRGD-mkXgRVLkpKbnGkrTPak204J1S7up114XchpWvPQ)  
  <sub>scanx.trade, 17 hours ago</sub>  
  Novo Nordisk won a preliminary injunction in The Hague against Ceban Ziekenhuisfarmacie B.V. for selling an unapproved compounded semaglutide nasal spray.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.33 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 40.37 (-2.6%), 50d 39.88 (-1.4%), 200d 42.55 (-7.6%); 50d below 200d
Momentum: RSI(14) 42.6 | MACD -0.005 vs signal 0.169 (histogram -0.174)
Returns: 1d -0.5% | 5d -3.5% | 1m -5.5% | 3m -5.7%
52-week range: 35.29 - 63.98 (now 14.1% of the way up)
Volatility: ATR(14) 0.99 (2.5% of price) | annualised 20d 29.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 173.21B
Valuation: trailing P/E 9.96 | forward P/E 11.20 | P/B 5.30 | PEG n/a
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
Price target: mean 44.67 (+13.6% vs last close), range 38.57 - 62.68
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

- [Procter & Gamble Company (The) (PG) is Attracting Investor Attention: Here is What You Should Know](https://finance.yahoo.com/markets/stocks/articles/procter-gamble-company-pg-attracting-130009034.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Zacks.com users have recently been watching P&G (PG) quite a bit. Thus, it is worth knowing the facts that could determine the stock's prospects.
- [Procter & Gamble Hit a 52-Week High in November. Is It Still a Buy?](https://www.theglobeandmail.com/investing/markets/stocks/PG-N/pressreleases/9287976/procter-gamble-hit-a-52-week-high-in-november-is-it-still-a-buy/)  
  <sub>The Globe and Mail, 2 hours ago</sub>  
  For all the hype that often surrounds growth equities, it's blue chip stocks that are having a moment in 2026. Or plenty of moments.
- [4 Consumer Staples Dividend Stocks Retirees Can Count On Forever](https://www.google.com/goto?url=CAESqAEBxCJF1xGSWUU6P8qrnulG_D1PQXUcr2n9_QSLVYXMB-xUxjHVNym1aF3ldzRxAwv3OVXYc2SD3eWPVYF_V9EtpSirsDlpAvg6j4uwwPSspjnu0X1zp2GxikY-JPTPNyVnUC3-WcjbiRQ286inxWqE9KeK32aYTAEM3PZANOxXUGLcdCpwQeQSnOpjk8uHGhg0d_WVwxvkhYMCmvuaV6GB1-rCbFN5hqI&gsessionid=kSOwFPTR7-MDZvYa4EKaewxdQT_tH2PYEkzdmmdKbgFn20i0iXw9iw)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  P&G, the group's reliability standard, has raised its dividend 70 straight years and generated $16 billion in free cash flow, easily covering payouts.
- [Procter & Gamble's 11% annualized return since 1972 now outpaces Nvidia as the AI trade struggles](https://www.google.com/goto?url=CAESoQEBxCJF10So981mX8W6tQtbCYCH9g8rMx3BlpVr1P_bH6vVIw0HhsQmPnW5ja4bymEmxjfs2vRk3lgjQ4MUZ7pQD5PIvXw-nZzL5Y_pGOQp84XdfB0jG6io7uT9EL9x2cWr8hBYL_oYjUQzfk02g6Isf0XAqaKmTScPiAbLOhH2KJrdGGXwT468nV7v_oNfJeaYD90p07wiClc93iTR49Bafw&gsessionid=kSOwFPTR7-MDZvYa4EKaewxdQT_tH2PYEkzdmmdKbgFn20i0iXw9iw)  
  <sub>Yahoo Finance, 43 minutes ago</sub>  
  For investors seeking a buffer for their portfolios from the AI stock storm, value stocks may be a safer bet. Shares of AI companies have slid substantially...
- [IYK: Consumer Staples Dashboard For December (NYSEARCA:IYK)](https://www.google.com/goto?url=CAESugEBxCJF16Oj0Qxrg3AJGnnXlw3NvOKSpdRXBQjJ_zle4oAPEpGHNnWQJizWKb5IaHgLCORefEjAX_pqTp3EExzUDWw0x1dL15j-1f1bTtglf-tUQW59r1yeOWHKXFfoOm2M-nahxYXHfDM-6bTjxaviADH8IvjbVXY7eKvEiMk8_X1UwTh6n-mTh4T6eKm2B1CqwI-lhP3E4zS8F_ICIiNdYyGCwy6qxN1-PKDoZjjMqyp1bypvRetsuD0&gsessionid=kSOwFPTR7-MDZvYa4EKaewxdQT_tH2PYEkzdmmdKbgFn20i0iXw9iw)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  The iShares US Consumer Staples ETF is a compelling alternative to XLP with a broader sector span, trading at 22.77 times trailing earnings versus 26.18.
- [PG&E Corp. stock outperforms competitors on strong trading day](https://www.google.com/goto?url=CAEStQEBxCJF1-pu7Q09FfXpOdUcWI2SmSgMt9VKnGmxvf8DGG0aywpTWg9DXNcAtLStn11-SmBWnJXx0OK6_vx1BsZfinkw19Eb_Hi5yBLdoHaUv-TDDJ91CH8hjSKdJsNByRy5rZHdSzO0QjdFvznjTScbbjGgLCUDvxR5sB93tSrEGaOTnZIKQVp0_fxobH5w-j8Fg10AXH5XTcDxx0ZlJzuxu_MPWBX71loqGmf2_YvqTRQ-KQVF&gsessionid=kSOwFPTR7-MDZvYa4EKaewxdQT_tH2PYEkzdmmdKbgFn20i0iXw9iw)  
  <sub>MarketWatch, 17 hours ago</sub>  
  advanced 6.18% to $14.43 Monday, on what proved to be an all-around poor trading session for the stock market, with the S&P 500 Index.
- [Can PG Protect Brand Strength as Consumer Spending Softens?](https://www.google.com/goto?url=CAESrgEBxCJF1wsfHBzZB1FjpvHafw_fmLvquXvlcGbLhF17BZSYs73yskO2WSoT5RqJtEdkXR3O74Ccoc0PimZqnvWA-lglMnU8OKm0R4Q5WKZl0Si6iRWQ3MHAcqR0_fNlPM_ln-lqwpx-OFGGK9U7resvyxBaEiA5CkD-BnzT8sHhGt1E89V-7VutWnrRViTA6Q8zj_2qTqxp8REU3Yv6lhbaoObxGEBoRMIlLtMBgWw&gsessionid=kSOwFPTR7-MDZvYa4EKaewxdQT_tH2PYEkzdmmdKbgFn20i0iXw9iw)  
  <sub>TradingView, 24 hours ago</sub>  
  The Procter & Gamble Company PG faces a challenging consumer environment as persistent inflation, economic uncertainty and cautious spending pressure demand...
- [Procter & Gamble Is Up 20% in 2026: Is Its Dividend Still Worth Buying?](https://www.google.com/goto?url=CAESmAEBxCJF19PXZEd0f9BGAR7c_GwI2lU-nQHme9Y-HZAxvdStzkDnokUMVdiENNKXx3_Pjr_sfXslkQPpYbdrGocB0xQhYeEK1bVZHauLnbcwk8eBrPwVijp9v_U95I9dPJNtjC_VdrUllTVjHiwJX_APxloRGgftpTAFFIcbwkcAxUzEEX7yKQhWKBuqs9kk6dFtD3aIoMMcgw&gsessionid=kSOwFPTR7-MDZvYa4EKaewxdQT_tH2PYEkzdmmdKbgFn20i0iXw9iw)  
  <sub>TIKR.com, 14 hours ago</sub>  
  Procter & Gamble stock is up 20% in 2026. Nearly all of that came after its Oct. 22 quarterly report, when organic sales grew 4%, mostly on volume.
- [Procter & Gamble stock holds steady near support and resistance as buyers watch for a reversal: weekly analysis](https://www.google.com/goto?url=CAESkwEBxCJF1xhvRiSAsvGeWYyRs0aEExgfbqp3gI6cr334F-G87z5gQzC-VGxllLzLHTKJcXtLBZUVLdTSXabvILHa14S8Giy4f4Z8CyeQ2qShWnzz6TYOEYIvQGdiDUN095cgXHNITwupvnS-nmW3M-dlroEscjNaCXB2Gc3pBwfJODaTSCzxgXyvc8j8l9AgXWL27uQ&gsessionid=kSOwFPTR7-MDZvYa4EKaewxdQT_tH2PYEkzdmmdKbgFn20i0iXw9iw)  
  <sub>Traders Union, 36 minutes ago</sub>  
  Shares of The Procter & Gamble Company (PG) are trading near $173 after a subdued week where downside price momentum has left the setup technically oversold...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 172.58 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 173.01 (-0.3%), 50d 165.57 (+4.2%), 200d 151.26 (+14.1%); 50d above 200d
Momentum: RSI(14) 55.2 | MACD 2.393 vs signal 3.145 (histogram -0.752)
Returns: 1d -0.1% | 5d -2.5% | 1m +1.6% | 3m +17.4%
52-week range: 138.04 - 177.08 (now 88.5% of the way up)
Volatility: ATR(14) 2.55 (1.5% of price) | annualised 20d 13.0%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 399.99B
Valuation: trailing P/E 25.99 | forward P/E 23.20 | P/B 7.36 | PEG n/a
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
Price target: mean 178.57 (+3.5% vs last close), range 151.00 - 197.00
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

- [Royal Bank of Canada (RY) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/RY/)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Royal Bank of Canada (RY) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through...
- [(RY) Long Term Investment Analysis (RY:CA)](https://news.stocktradersdaily.com/canada/ry-long-term-investment-analysis_20261215_a0dba6)  
  <sub>Stock Traders Daily, 3 hours ago</sub>  
  Political Decisions Influence Royal Bank of Canada RY and Investors Should Listen.
- [Royal Bank Of Canada (RY) Stock Forecasts](https://www.google.com/goto?url=CAESjwEBxCJF10oBPw1dQGh3tGLnl67GHEE7nTMfUcUWcy0uNV7v-CBWwJv8XMO2sZ1DRIfyRd4HFVOF8Njz6yCH6Sf21iBis7FyUbs8coe0pctHs4PY8WaZDHZ5VsvFAMDRItmgbivDwxHSqRB-Jgq5cPXKnOmKyW063ti-hXD59k9cRaqk3uRo8d0qgtIAu2CHNw&gsessionid=VvalPpPh03BklqQWRJ-_DF-4Cw3duNNfS5HwYBIvIlQSgQA1t1vC1w)  
  <sub>Yahoo Finance, 16 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Goldman Sachs set to lead rivals in US equity capital markets in 2026 - report (GS)](https://www.google.com/goto?url=CAESrQEBxCJF11_Hyq0Y_JFNut45RzSQTdpuf2qyyJMxDOuFN0lLjZCmJ-TeUmyEuu-m92lT-geQyUz92_r9GNWQXl6R1IQKUZ-YpM8lNODYeW1dr23wYpawjRDPEYQf1C2bmkViitWS1-_hF3LQ6AGIViu7QQ55CksxJ42Pwp7Rn3YGhgCLK9KvK_00IQKNXisJqaPQeUA87VEVkB5Xov0VBkLvORZNn3ZaXuqanfaJEw&gsessionid=VvalPpPh03BklqQWRJ-_DF-4Cw3duNNfS5HwYBIvIlQSgQA1t1vC1w)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Bloomberg credits Goldman Sachs with $85.2B of U.S. equity and equity-linked underwriting volume, ahead of Morgan Stanley at $74.9B.
- [Media Advisory: 2026 Roundup of Canadians' top financial anxieties](https://www.google.com/goto?url=CAESogEBxCJF13U8vnFKi3aFZy0K5Yl63XJk19-q2BPK48-Yh75TYnkXuIV3E3APWGIMRXkT7DpAkAXRbLoE3pNpEeQ79TTfe5nyOnZHE35w_XmZcZ_N5vVNIxnb1WJZFKsM0Mm4AeNNoxAyc58F2jyRKJb0vhugh-KiQvMqz1BH5Rq0ezlVl_CeRbmMNi63-qdDcadZWW63KhusTGF1NpejlArrCeA&gsessionid=VvalPpPh03BklqQWRJ-_DF-4Cw3duNNfS5HwYBIvIlQSgQA1t1vC1w)  
  <sub>Quantisnow, 3 hours ago</sub>  
  What's causing restless nights for Canadians? Year-end summary of top concerns about finances, with advice from RBCTORONTO, Dec. 15, 2026 /CNW/ -- 1.
- [Royal Bank of Canada Stock Faces Downside Pressure as Valuation Concerns and Economic Uncertainty Overshadow Earnings Growth](https://www.google.com/goto?url=CAES2gEBxCJF1xvzvEkeidlrl2Vy96j09BrclzVm0CZMT-1CtUjoxSK7l6n1cwabtvgP7mc23h3Ggl3EHrazKr0C-62pMwmt45DFoM7tGioWrLfE-fLfm6rr6y-Kd4UKR0d5R0rdSvIglWnd6YudPGR6tx6KShyv0AgXE9NhxQrsjT34vMKafVKJ4iS4Oufi3HIHd0RhqzNJQoBXWsIF75-6qmyuiqjJwx_GHwxCUryjuvQ8KKmpaOYf5mLdFrky1Lteoy1-4JQsdfyYa4pGzKhyqZRaoQnBYWmCMzORIw&gsessionid=VvalPpPh03BklqQWRJ-_DF-4Cw3duNNfS5HwYBIvIlQSgQA1t1vC1w)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Royal Bank of Canada Stock Faces Downside Pressure as Valuation Concerns and Economic Uncertainty Overshadow Earnings Growth.
- [Royal Bank of Canada Issues Senior Global Medium-Term Notes Due 2029](https://www.google.com/goto?url=CAESswEBxCJF10ryx8MzFOBkQLKfEhT-MKDckFC9EQ8GEQi_GuEfY4yLU3RYxi4JpRBPblx6QvduCO-RYb-LHt2jgsVs3J4lc3z8gyJQUbTFxh4KXKZ-GcnFej8E-WXU2vfVNZqzqCNXPuL6Q9yWzqGTVwHUe9qM2Q6Rhf9bYlivxVU_NZMeVWNm7L8rGUyIHWrsSRDajUQGnHPHWicXsrwVtUYCMBA5AffLwwJOz4Bo1WuJ3jj4jw&gsessionid=VvalPpPh03BklqQWRJ-_DF-4Cw3duNNfS5HwYBIvIlQSgQA1t1vC1w)  
  <sub>TipRanks, 10 hours ago</sub>  
  Royal Bank Of Canada ( ($TSE:RY) ) has provided an announcement. On December 14, 2026, Royal Bank of Canada issued $1500000000 of 5.498% senior...
- [Barlow’s Research Roundup: Two TSX stocks on list of ‘bunkers’ to protect from global downturn](https://www.google.com/goto?url=CAESzgEBxCJF1_jgKJFlWmq2kqPK4GczxOCrSPc9ytYtvqDbRve66BQVRmw359C-DtMDB2QWOu7zgFCPmFe2nc1a30QQy1_DyFRcZV104iuywS3S7Un1n9pRGEg45qid_2Fs-eFG1R6IfrPNJZ40x9orKKiDp3RpKU7MH11nbLKTHriFBrd3qPpQBl4LlL55SkI24JAOl7MagIehOOJOGZ5nJqK4lynzo1fXOvgLzVy2Hlm4IVXvYlMdCs1sohjg9Q4tBh8ERWRWQtTlI4qzxgbR5g&gsessionid=VvalPpPh03BklqQWRJ-_DF-4Cw3duNNfS5HwYBIvIlQSgQA1t1vC1w)  
  <sub>The Globe and Mail, 1 hour ago</sub>  
  Daily roundup of research and analysis from The Globe and Mail's market strategist Scott Barlow. Global cycle turns. BofA Securities quant strategist Nigel...
- [Royal Bank of Canada Issues Series J Medium-Term Notes | RY SEC Filing - Form 6-K](https://www.google.com/goto?url=CAESrQEBxCJF1wWx9_Q7NZxpi4z1cqnGD7jIgakKYgCFaNkPfc0cvLVhTWkw2UHEW7RA7xku0QaRanilnQk_gSiYzgROdTXThfFDJXBjLYqJFnIA8lSJAWfS7cPLDyIUog44_tKNpwbm0uD62f6TA5o1QiiKxqa5MupIez8uLG7c7irBL6yyhw_xXX-dX2mtM-CkFK1SsBzEifozDk6WmB_GqfPGT2qnN1ZjcNrN-gWxvQ&gsessionid=VvalPpPh03BklqQWRJ-_DF-4Cw3duNNfS5HwYBIvIlQSgQA1t1vC1w)  
  <sub>StockTitan, 16 hours ago</sub>  
  The notes were issued under a Form F-3 shelf registration. The filing includes opinions on the notes' validity and U.S. and Canadian federal income tax.
- [Canadian Imperial Bank of Commerce (CM.TO) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZAHEIkXXdemuhYURHsNqxiR9eQhIlOH8XvEaMNbgmPzizxqNtB6E1W4aCbNmAxsqcf0FVnrvHEyXxR6Yqv6SSG9W2hQFseDN0wWJMzg19U9YWi_v3RO1hkt6nW1dKhw3bg0VLBY&gsessionid=VvalPpPh03BklqQWRJ-_DF-4Cw3duNNfS5HwYBIvIlQSgQA1t1vC1w)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Find the latest Canadian Imperial Bank of Commerce (CM.TO) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 177.66 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 186.82 (-4.9%), 50d 194.79 (-8.8%), 200d 192.77 (-7.8%); 50d above 200d
Momentum: RSI(14) 30.3 | MACD -4.488 vs signal -3.710 (histogram -0.779)
Returns: 1d -0.3% | 5d -6.2% | 1m -12.2% | 3m -12.2%
52-week range: 157.85 - 217.87 (now 33.0% of the way up)
Volatility: ATR(14) 3.78 (2.1% of price) | annualised 20d 24.5%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 244.45B
Valuation: trailing P/E 15.53 | forward P/E 12.75 | P/B 2.58 | PEG n/a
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
Price target: mean 204.00 (+14.8% vs last close), range 183.07 - 220.99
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

- [Teva Pharmaceutical Industries Limited (TEVA) Latest Stock News & Headlines - Yahoo Finance](https://ca.finance.yahoo.com/quote/TEVA/news/)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Teva Pharmaceutical Industries Limited (TEVA).
- [Teva Launches Two Interchangeable Denosumab Biosimilars in the U.S., Expanding Its Global Biosimilars Portfolio](https://www.quiverquant.com/news/Teva+Launches+Two+Interchangeable+Denosumab+Biosimilars+in+the+U.S.%2C+Expanding+Its+Global+Biosimilars+Portfolio)  
  <sub>Quiver Quantitative, 1 hour ago</sub>  
  Teva launches two denosumab biosimilars, expanding its portfolio and enhancing access to treatments for osteoporosis and cancer-related bone complications.
- [MedinCell S.A. 2027 Q2 - Results - Earnings Call Presentation (MDCLF) 2026-12-14](https://www.google.com/goto?url=CAESnQEBxCJF17HV8dv3LoJXj2PCOa9EPA1I5-tqQ7QGiUrEqt-yzmFsYrFSHKr0ohJjr1fongGxxUmuHw0tZIl8XWQ5vGtY2W5zdsYpTIp7KHinacRTyuiDwTb8u-A1T7_kqp8FDMGhZvd63-75r9FQdxeu73oB7muhmH0xNpdSNY4Qjr373-EJqZ0Yl58YQ2OjHf0Oqw1fGiY7A8PfPGHw&gsessionid=owEztpJEbLhjlQ9i1n0WTGDl4iW9K67GGjZgN_HdA4zba6QQl5LoMg)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  The following slide deck was published by MedinCell S.A. in conjunction with their 2027 Q2 earnings call. View as PDF. FY 2026-27 I Half-Year Results.
- [MindWalk Holdings Q2 2027 Earnings Call Transcript](https://www.google.com/goto?url=CAESmAEBxCJF15oTPy37PrK2J7ruCAG6LGRQIuD8B8ZH9uccaaikazc9LPZyd0zk1_h5T2j2cnodcZT1J21CMOYfxbTzlXrt8UTqnFZjSua-aREGPtOdt-MzM6kG-Uxonqg8bQ3wnwn7oLPiVZj777qagKoqJ1bU8flXDknV0lnywdPEFVV3_iKFYFp51wO3_7OTNKdBy7wLI_Pd5A&gsessionid=owEztpJEbLhjlQ9i1n0WTGDl4iW9K67GGjZgN_HdA4zba6QQl5LoMg)  
  <sub>Benzinga, 16 hours ago</sub>  
  MindWalk Holdings (NASDAQ:HYFT) reported second-quarter financial results on Monday. The transcript from the company's second-quarter earnings call has been...
- [TEVA Jan 2027 43.000 put (TEVA270108P00043000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXr1RuWymp164kbrVWfyTkNgOIvysLNAlPzBOeSB_UVyl2q2eXwJKMr-f6pCOGCU4y8oG5rYdeMB4_fKyiDvT_0jvrNXWsNEOXbaGj8nvKDCpuyJZyHoTRp29ITFmYZ6_zBIBadv7OgWOL4gmsio8&gsessionid=owEztpJEbLhjlQ9i1n0WTGDl4iW9K67GGjZgN_HdA4zba6QQl5LoMg)  
  <sub>Yahoo Finance Australia, 10 hours ago</sub>  
  Find the latest TEVA Jan 2027 43.000 put (TEVA270108P00043000) stock quote, history, news and other vital information to help you with your stock trading...
- [Earnings call transcript: MindWalk Holdings posts weaker Q2 2027 revenue By Investing.com](https://www.google.com/goto?url=CAESwQEBxCJF16Z-REXnNTBTX4Htx40Ce4lcnvnhg7UY34UbhRk_JL2LifYKHphHUNo62IcPRnTEtYgx49ck2FNBdI3Fphs50M8BYFF3lkCMfLOMpQg4OILcWT47MueiTT88bflgHOeu0BntcofXiInFs-IFF7nUCx8mNKiDhVLH-S2YToYxx0aMOyDqicMtpLhXqMQWGpiKoL89biND68U7xmzlLF5hPCN40B0fZI2ZlwR41rpRD2RwJydT9lBSb5HhPna1&gsessionid=owEztpJEbLhjlQ9i1n0WTGDl4iW9K67GGjZgN_HdA4zba6QQl5LoMg)  
  <sub>Investing.com UK, 16 hours ago</sub>  
  MindWalk Holdings said second-quarter revenue fell 19.5% from a year earlier, while losses widened, as the company pushed ahead with a major restructuring,...
- [Teva gains as investors appear to lean on recent growth, biosimilar approvals, and improving balance-sheet momentum](https://www.google.com/goto?url=CAES1QEBxCJF13OQ6PR3JXHpojsmui_CRf0JITKVrj9UHq3pOX8GrVT_UzS_gABqEfb-wY9MDg0d1fHQs5HY0tozG7KckC26Y6VnjXGWKWRg8AkB2V-pZjjIF8uNJkEBCCz8zRzeXK5uCbBSXUSJR0Nze4fx8dyoFfDhVKDt79A7mBHYcekx7RlPgiIFKQ4Ruu7Z7OeN0jNjGToXhrD8S2e-IxfLtlmW-LKtMlxoBFjdmZgpHKMxXaGS-oIPqYu11idFGhw0Ym2ce--5SBOJpsE2_iKrafHSEQc&gsessionid=owEztpJEbLhjlQ9i1n0WTGDl4iW9K67GGjZgN_HdA4zba6QQl5LoMg)  
  <sub>Quiver Quantitative, 17 hours ago</sub>  
  Teva Pharmaceutical Industries Limited (TEVA) is up 3.6% today. Here is some analysis on what might.
- [MindWalk Holdings (HYFT) Secures Multi Year ReefIQ Commitment](https://www.google.com/goto?url=CAES0wEBxCJF1-UL20MWCWea5hu9ojD1oQoKoaqk3em0G78gsN4VEKIREeDBUMNjUrM1dca7U8LTJFWd6YfKPA3uan_5vWt3q1zCf4d3AXE6ap1Y-psCQU8p6JmsknZD4Hktv1YwAUpjpAlP8EO9ntLM8U6_rmRpgLP3ggmEQhJjaF57c_dt5yN87Nxduz8Z6ZKG2FoRlcVce371qE2wRzqRT-BRy78ZX7CZWSi_ede1BnJBiIFgQbVjJtiXAjCTmTQOEyc5DsZ65lEohPwmWn6iNDcwdMiB&gsessionid=owEztpJEbLhjlQ9i1n0WTGDl4iW9K67GGjZgN_HdA4zba6QQl5LoMg)  
  <sub>Simply Wall St, 11 hours ago</sub>  
  MindWalk Holdings (NasdaqCM:HYFT) announced a multi-year ReefIQ commitment from Teva Australia, expanding its pharmaceutical client base.
- [TEVA Dec 2026 43.000 put (TEVA261218P00043000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXOzydkIXyKLpV7f91BOLkW_qGNU4K6RCbROJwSYUWd0uyvHch28NBz0IXIB_OuS-3W2_YdwJmfJvZF-4kFvZfMsaCpwtZTL5lJDUcNXtr0IO-p_3EwbItXmAcBKsXl7aMH1sEtXDtkBuTzR7s9S4&gsessionid=owEztpJEbLhjlQ9i1n0WTGDl4iW9K67GGjZgN_HdA4zba6QQl5LoMg)  
  <sub>Yahoo Finance UK, 21 hours ago</sub>  
  Find the latest TEVA Dec 2026 43.000 put (TEVA261218P00043000) stock quote, history, news and other vital information to help you with your stock trading...
- [BofA's Jason Gerberry: Eli Lilly, Teva, United Therapeutics are top 2027 biopharma picks](https://www.google.com/goto?url=CAESswEBxCJF1xuZHiCDIxKy2sNuAstcfMj5FN6aYEhtj-SnHrWiOe75ru0K6CoMKEGAfWN2OGUahpFD91Crx3-dgV5EQJSuHutglqERGrNhcwPEeK7adMOLTkYa3RjhgZciZlvsptSvP6RkcX7qr0hc_0pMnpDgARC8pzIttAZV3OiJZjomz8KeeLR0J0c0DQQ5rqjHXtH9tQlL4nMLqpjMrMdptAdJsxTpkYbWEmSMNDgzY_XNXA&gsessionid=owEztpJEbLhjlQ9i1n0WTGDl4iW9K67GGjZgN_HdA4zba6QQl5LoMg)  
  <sub>CNBC, 18 hours ago</sub>  
  ... and Financial News, Stock Quotes, and Market Data and Analysis. Market Data Terms of Use and Disclaimers. Data also provided by Reuters logo.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.32 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 39.56 (-0.6%), 50d 40.60 (-3.2%), 200d 35.66 (+10.2%); 50d above 200d
Momentum: RSI(14) 47.7 | MACD -0.708 vs signal -0.578 (histogram -0.130)
Returns: 1d +1.9% | 5d +0.0% | 1m -11.6% | 3m +2.1%
52-week range: 28.35 - 44.50 (now 67.9% of the way up)
Volatility: ATR(14) 1.33 (3.4% of price) | annualised 20d 42.4%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 45.88B
Valuation: trailing P/E 91.44 | forward P/E 12.56 | P/B 5.75 | PEG n/a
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
Price target: mean 50.54 (+28.5% vs last close), range 42.12 - 57.00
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

- [TM Jul 2027 300.000 call (TM270716C00300000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TM270716C00300000/)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest TM Jul 2027 300.000 call (TM270716C00300000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Toyota Motor (NYSE:TM) Stock Picked Up by Analysts at Wolfe Research](https://www.marketbeat.com/instant-alerts/analyst-toyota-motor-nyse-tm-stock-picked-up-by-analysts-at-wolfe-research-2026-12-15/)  
  <sub>MarketBeat, 31 minutes ago</sub>  
  Wolfe Research assumed coverage on shares of Toyota Motor in a report on Tuesday. They issued an "outperform" rating on the stock.
- [AtriCure Launches 30mm AtriClip FLEX-Mini Device](https://www.google.com/goto?url=CAESsQEBxCJF13B5MID4f-IRizs4kTxcFIJUgBiC6KZnvVC2MIew2qm4_GXHaNtQrWokOlIH-WQZKPSzWzH9M5jFHDn-rPlDRDfaJZjVB5_9V4xI96FSn8WBQspHnvaV7-KgfZSOZeGNzW58ox4NiyBTSNP2nLpIZqo9v4S8EgYXYe-61l71NnElyTC5QNOexF8TztCmlzTsDtaltH-se3C69vUtfifsBcgd1xTXSWQgCGnSnE4&gsessionid=lqOIx11i0TGJz6zIh_QrxFQvka72-GtfZZDLr6tw29xNhexfSutFkw)  
  <sub>StockTitan, 2 hours ago</sub>  
  The new size complements 35mm to 50mm options for surgical left atrial appendage management. The AtriClip platform has been used in more than 850000...
- [(RMAX) Optimized Trading Opportunities (RMAX:CA)](https://www.google.com/goto?url=CAESmQEBxCJF11fk9-DdmRSOFECbk1zwXxRUcdByyQzeYguf1zIaMhAu1ispf-PDJBSkfBkLMRgtqrVnqtpKgSGTVSr7qGR1XuOSWZkF5SvYC_WFh7f-A4T6G04rl-Zc_eSohPpeyf_XWYCWqW1zh9Ot8PI6X-NV_XzWvsDWThM0X1tmHZ-UuYK2_R1PbHk93hzir8Vm1J-bmahgnaQ&gsessionid=lqOIx11i0TGJz6zIh_QrxFQvka72-GtfZZDLr6tw29xNhexfSutFkw)  
  <sub>Stock Traders Daily, 3 hours ago</sub>  
  Optimized Trading Opportunities for Hamilton REITs YIELD MAXIMIZER TM ETF (RMAX) with Buy and Sell Indicators.
- [36 New 4-Star Stocks This Week](https://www.google.com/goto?url=CAESfAHEIkXXbP-zaLcU3W_HshmFo7Gt_sTsyYbuFsX5hCd8in43qRvChfXIxxZXQgg44HNGQwDPEZWNAZD_XY_ry--cPShhI_BZLL9qvNcTrDT5XS3MOXYzOjtYHYeH9oK8P0M1LNtgHf2MV-NUMopVfkupPykorHdU5dZjyJE&gsessionid=lqOIx11i0TGJz6zIh_QrxFQvka72-GtfZZDLr6tw29xNhexfSutFkw)  
  <sub>Morningstar, 22 hours ago</sub>  
  Tesla and AMD are among the stocks that fell into undervalued territory.
- [Bimergen Energy to Present at Noble Capital Markets’ Emerging...](https://www.google.com/goto?url=CAESqQEBxCJF12iBn6xCb1RWxHp1UaJPXTkrB3oPBeR245nA88TAUv7pmYvTICBNesKbHnJM84hT4pn9MD5ug8vTpzA3eX2f0WU1yWx7VBeCjGK3JnycY85XayLlSu33gKvSzXueDDJnpWQiEIdB413yPdrc-CtO150KTTkZ7GYifD84dRG-P00O6ZjOZIc-8wv9iljY5nfnbz6zJR1YiJqfOppHLMBFGxXLR2vU&gsessionid=lqOIx11i0TGJz6zIh_QrxFQvka72-GtfZZDLr6tw29xNhexfSutFkw)  
  <sub>Quantisnow, 3 hours ago</sub>  
  NEWPORT BEACH, CA, Dec. 15, 2026 (GLOBE NEWSWIRE) -- Bimergen Energy (NYSE:BESS), a U.S.-based renewable energy infrastructure developer, owner and operator...
- [DataMEDS AI, Inc. (MEDS) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXX-I5DVh6EB6OQmV1hzwDTpXpoiERTqqVYwI9VYS4xo0ZqIZ4TI7VZovwrwskdZjHDzE0r_CqB1kxfqOdrEvoxCWe7PtEnDWQuaM48MsJnnq7MsEWdairJ9jgW_GUKfA&gsessionid=lqOIx11i0TGJz6zIh_QrxFQvka72-GtfZZDLr6tw29xNhexfSutFkw)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Find the latest DataMEDS AI, Inc. (MEDS) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Bimergen Energy to Present at Noble’s Conference on Dec. 16](https://www.google.com/goto?url=CAEStQEBxCJF14x8Tohraci6ydC812ammE-ljnANzVmhelDmzmMrYZZalQDd_noEi21tBSAHHp6kl2LecE1k_fQ8JFaMY0Nfpbp9ddp2CljeagnwjeAqF8tvLt3m2sKBMzm_1YOIk7IebzG5V_koXFbxloYElR4Kr-tTC8XnEMHVTSFnqMjX5bmhRwVB5pauMAJzUuVl3_dlFozJLud_hsCAgBkOlEkfMALNv_kPU4-D_pGSaUpjfhoh&gsessionid=lqOIx11i0TGJz6zIh_QrxFQvka72-GtfZZDLr6tw29xNhexfSutFkw)  
  <sub>StockTitan, 3 hours ago</sub>  
  Co-CEO Bob Brilon presents at 9 a.m. ET, covering $10.9 million in combined Q2 and Q3 2026 revenue and taking questions on about 2 GW of development...
- [(EMAX) Strategic Market Analysis (EMAX:CA)](https://www.google.com/goto?url=CAESkwEBxCJF1yByd_TeLffwkVuY3VtUORjnRBF8LEeY2xILRi_cmj5DLYOXmh6zlq5yGZv43Dud1QLbb6YmBVXI-v5Ax6VSIdnl_HgpPh5FXWV0yq-jKdn9DTrjpzdvE4Ed_gNWNPU3csDx9kHXc5DTHdAqLeLNqKhvCWQaiaIsZG_n39oV4oQDz5YwDSiazwsqiwUs_6E&gsessionid=lqOIx11i0TGJz6zIh_QrxFQvka72-GtfZZDLr6tw29xNhexfSutFkw)  
  <sub>Stock Traders Daily, 7 hours ago</sub>  
  Strategic Market Analysis for Hamilton Energy YIELD MAXIMIZER TM ETF (EMAX) with Trading Signals.
- [Edgewater Wireless and Carleton University Collaborate to Advance Physical AI Innovation](https://www.google.com/goto?url=CAESrQEBxCJF11NK0qW2OeA38V1_kWHBxO8q9I93pm9QuOMLdkw9kWeu2caP5wZuQGwlvymfYVrV_tB01JFdpD3wtHjjQ7TjJMPHcoHcDEPnOK-TNMuZ41vwAJ_dTTsMmkPLf7m9RlD9AU8mcjI6LswEt5WTo-CNItwuMo8ZktfeazBh8t6m1OG9s1lkBZ0EEWy954pJ8Nt8xlWO1Lrw8MbAzP5NL2qEj7aukakgnV6rOA&gsessionid=lqOIx11i0TGJz6zIh_QrxFQvka72-GtfZZDLr6tw29xNhexfSutFkw)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  OTTAWA, CANADA - December 15, 2026 (NEWMEDIAWIRE) - Edgewater Wireless Systems Inc. (TSXV: YFI) (OTC: KPIFF) ("Edgewater" or the "Company"), the industry...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 211.38 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 211.84 (-0.2%), 50d 203.84 (+3.7%), 200d 194.94 (+8.4%); 50d above 200d
Momentum: RSI(14) 52.8 | MACD 1.351 vs signal 2.363 (histogram -1.012)
Returns: 1d +0.7% | 5d -0.0% | 1m -0.5% | 3m +10.0%
52-week range: 166.50 - 248.29 (now 54.9% of the way up)
Volatility: ATR(14) 3.88 (1.8% of price) | annualised 20d 22.5%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 248.01B
Valuation: trailing P/E 9.64 | forward P/E 13.40 | P/B 16.82 | PEG n/a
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
Price target: mean 238.08 (+12.6% vs last close), range 230.00 - 253.00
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

- [ExxonMobil Holdings Corporation (XOM) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XOM/)  
  <sub>Yahoo! Finance Canada, 10 hours ago</sub>  
  ExxonMobil Holdings Corporation (XOM) · -6.73% · -11.35% · 2.87% · 25.67% · 27.28% · 145.74% · 9,482.89%. Key Events. Baseline. Advanced Chart. Loading chart...
- [Papua LNG set for positive FID this week, prime minister says (XOM:NYSE)](https://seekingalpha.com/news/4682512-papua-lng-set-for-positive-fid-this-week-prime-minister-says)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Papua New Guinea has increased its stake in the Papua LNG project from 22.55% to 25%, and the project will see a positive final investment decision this...
- [Is ExxonMobil’s (XOM) 2030 Plan Reason Enough to Hold It for 5 Years?](https://www.google.com/goto?url=CAESmwEBxCJF1-l3r9TcNMeX3IUdWCAOvhecEfvlL5kE-c0dEa75EcqA01pDZ-G5ZqJ5neckR83IjIxME3upIIr1w4Z2MDv9C6NNEHGPr-ufqxtpBLySKpugEW8ZUTU0iBZ6c58FztaJn-dBXaelPl4pZPHzOiYSCABOgSj7Tpy4Ar18-4fVvSn07LY1SrZH5ZBVROGMQlrFctWDJ9hEZw&gsessionid=AmmJcmxNkZJPzJK1E0BRxfFu8_djpkvp27SR7L8K8wCXFaAsBWtaHQ)  
  <sub>Yahoo Finance, 13 hours ago</sub>  
  ExxonMobil Holdings Corporation (NYSE:XOM) earned the seventh spot on our list of the 10 Best Blue Chip Stocks to Buy for Next 5 Years.
- [ExxonMobil (XOM) CEO spoke with US Senator Warren, explaining that a potential windfall tax on profits from oil would increase fuel costs, CNBC reports](https://www.google.com/goto?url=CAES8wEBxCJF18nYZAhjZRnar6CUWuKC9kFbM_KCm7fBKtM5eLWKkLW_4XJSfoIwK47hkinSs8GYtyewpDMK6dFQ2WbuBG2b4Rd9bo1Nm9PW6g1qzVrrSqQcxUjJKzu1d9mW8BPGNuq3h2qX2bv6xyw6xXufEUdhlRn7PkdDGCKAXLN1jh-k4c-0cp4zvq8TFmwE4Pfezpb2wqByjkKNM2TS4urMW4p5hDUXd_hS63BqmGca2uEp1qB75qsvmbHVPO_MyOPCSVE4pnWdJRU5zD8twhIzqgIwo0jIjFFe_7qVoTsYEZJ2wf-DLPdJXc1pEU7AzbBYOxI&gsessionid=AmmJcmxNkZJPzJK1E0BRxfFu8_djpkvp27SR7L8K8wCXFaAsBWtaHQ)  
  <sub>Newsquawk, 4 hours ago</sub>  
  ExxonMobil (XOM) CEO spoke with US Senator Warren, explaining that a potential windfall tax on profits from oil would increase fuel costs, CNBC reports.
- [ExxonMobil Warns US Senators Windfall Tax Could Increase Energy Costs](https://www.google.com/goto?url=CAEStQEBxCJF13NoG8m9vJBgYdmrRKN_PEVbkenvLGFBMya0QZ3cZ5CMHL2szVNfmbVJ5FtDtv6UuaN1PBEy30ADz4mbKXroY_CDgndxo9OrL4q_JCXbjUSTU9F2UYb9A-R8HgYkeWlzgtq3hQu5hUtt5tCV0x2cxVNdmHaQAX0uNSq_hunxQWr8kGI2U-pj4UlH2CsDoqUdy5GhzB69KH4VfUcwFNMB6pjjtHo80wYL2__bkjeeAf_f&gsessionid=AmmJcmxNkZJPzJK1E0BRxfFu8_djpkvp27SR7L8K8wCXFaAsBWtaHQ)  
  <sub>marketscreener.com, 3 hours ago</sub>  
  ExxonMobil told US senators seeking to impose a windfall tax on its profits that doing so could trigger fuel price rises, CNBC reported Tuesday,...
- [New Analyst Forecast: $XOM Given $188 Price Target](https://www.google.com/goto?url=CAESlAEBxCJF1wt71iCsOVHQC0No0ne70Fu7k6v3yJCNHpC2E1ocGvylj_uXGXabIP0gaCFmtfMoqfvFb5ojVu6c3qJNNtLg_QEwP5rXyJ-VGubZunSXFxSwL_2aqVoNEQ3otzjIrVcFZII2-zZ8lWbLYYbZy_LJO098PiHLuH33kpHLnuiad_PkC9cNNNgxaNPasST5DcIG&gsessionid=AmmJcmxNkZJPzJK1E0BRxfFu8_djpkvp27SR7L8K8wCXFaAsBWtaHQ)  
  <sub>Quiver Quantitative, 16 hours ago</sub>  
  We just received data on a new analyst forecast for $XOM. Ryan Todd from Scotiabank set a price targ.
- [24% Upside for ExxonMobil? Scotiabank Thinks So, and Here’s How](https://www.google.com/goto?url=CAESuQEBxCJF16JfZLZCE29K6Dg-zz6RrozbA3z4tP3XhPKr1d9uA332HG06U0g3BaAreEBp_La9h21nR9PQu5JE6Cqqs5JCtq5DzK4FmPgFYQf-KI4fuMNvVQzfxPcFnsUSvn7PO2qRp9kyrIY6u1m6cWWhxOMheaDuguoMMUKfTL5pPv54uafUOlNhMLqmJVVcC1H3HSGlg1ftt5erp3Z-8OqQxADf7dmU-pnHqREnS9ZwzPVhgGLuElV5hQ&gsessionid=AmmJcmxNkZJPzJK1E0BRxfFu8_djpkvp27SR7L8K8wCXFaAsBWtaHQ)  
  <sub>TIKR.com, 2 hours ago</sub>  
  Scotiabank initiated coverage of ExxonMobil on Dec. 14 with a Sector Outperform rating and a $188 price target, 24% above the stock's Dec. 14 close.
- [Marathon Petroleum Corp. stock underperforms Monday when compared to competitors](https://www.google.com/goto?url=CAES2QEBxCJF1z5R1z-1DSSRXx24nQBcHiqBMlRQs-yLV5A57z_CxvCeZtaNkQcN6KPT4yaG0cI6qP5LSHBil6_4pw3lDLstY6lEC9BsZrTOr82mc4qXNE6V2tjJTPjWmobRnCFa6U1FYcTHIqBi9hy5ZcKcIXjU0Lzhc-8fMr6Fyl1DBlCNeMXzRORkIY3l-LLdPvRmUO2_jKKW6rUDHtTIpNawQR21Yw97ENytyBS8FZ4anO3_IvGkWyEaDdYvJEETJ4o11LfADFhvvXC764ggrNTbNwQ4VBfqKd9M&gsessionid=AmmJcmxNkZJPzJK1E0BRxfFu8_djpkvp27SR7L8K8wCXFaAsBWtaHQ)  
  <sub>MarketWatch, 17 hours ago</sub>  
  slipped 1.01% to $344.20 Monday, on what proved to be an all-around rough trading session for the stock market, with the S&P 500 Index.
- [FutureFuel Corp. Stock: Rusty Business Getting Refurbished (NYSE:FF)](https://www.google.com/goto?url=CAESqQEBxCJF18VocPt6D2GE47P0VWWh7Bk_btnJ-3itfqnBI6TmrrAREk9iJOIasJu-jsjJuvR1r6UvKiPnCabPTztkSwxPluLdROoXi5_MCTGyW2YupA10_Q1BCaZ4Pw26yrYGqE_pEnJDKDVIlRlCK14BC4lY_rt9B-ehddWWVnURQn6erXbfRDOSKKgBBzzUHtvpKsgbQJJFw7ATs1yzQ9B9ZkgaaYIRdfHl&gsessionid=AmmJcmxNkZJPzJK1E0BRxfFu8_djpkvp27SR7L8K8wCXFaAsBWtaHQ)  
  <sub>Seeking Alpha, 26 minutes ago</sub>  
  The bull case for FutureFuel (FF) stock: if weak 2025–2026 results prove temporary, $20 million in annual net income would imply a 6x P/E at about 0.8x...
- [Exxon warns an excessive windfall tax could cut...](https://www.google.com/goto?url=CAESmgEBxCJF18uLm3DQysSwpiHcuo6hVhEh5KsX64Ok6SUgl3qlqKobJFQFkTMWfmczFGv0uJXz2UQriZhB8gMmZNPEosco3oiZfSkhUYHCMJeWW3raVrcX18hO5Pj-aEPg8zCz7q13WtGnZcxFnGPuGyesJJo_vd6NP8K_tMDkGeS0Phwou_rtyWYVxdeCoHM21ElVktbqRtTOSCFU&gsessionid=AmmJcmxNkZJPzJK1E0BRxfFu8_djpkvp27SR7L8K8wCXFaAsBWtaHQ)  
  <sub>Pluang, 4 hours ago</sub>  
  Exxon told U.S. senators that an “excessive” windfall tax on profits during the Iran war could reduce investment and oil supply, raising fuel costs over the...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 149.72 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 159.66 (-6.2%), 50d 168.19 (-11.0%), 200d 157.55 (-5.0%); 50d above 200d
Momentum: RSI(14) 27.6 | MACD -3.632 vs signal -2.770 (histogram -0.862)
Returns: 1d -1.0% | 5d -8.0% | 1m -12.2% | 3m -8.3%
52-week range: 114.68 - 187.25 (now 48.3% of the way up)
Volatility: ATR(14) 3.66 (2.4% of price) | annualised 20d 26.3%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 610.74B
Valuation: trailing P/E 15.40 | forward P/E 12.18 | P/B 2.30 | PEG n/a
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
Price target: mean 184.43 (+23.2% vs last close), range 162.00 - 213.00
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.00 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 26.34 (-1.3%), 50d 26.98 (-3.6%), 200d 27.45 (-5.3%); 50d below 200d
Momentum: RSI(14) 34.2 | MACD -0.199 vs signal -0.198 (histogram -0.001)
Returns: 1d -0.3% | 5d -1.2% | 1m -2.1% | 3m -9.8%
52-week range: 25.44 - 29.49 (now 13.8% of the way up)
Volatility: ATR(14) 0.21 (0.8% of price) | annualised 20d 10.4%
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
Three-year record: +10.6% a year | beta to the market 0.35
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
Shares outstanding: 27.60M | fund size: 717.60M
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.46 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 29.43 (-3.3%), 50d 31.35 (-9.2%), 200d 30.13 (-5.6%); 50d above 200d
Momentum: RSI(14) 29.0 | MACD -0.655 vs signal -0.637 (histogram -0.018)
Returns: 1d -0.1% | 5d -3.7% | 1m -7.6% | 3m -14.2%
52-week range: 22.36 - 34.10 (now 52.0% of the way up)
Volatility: ATR(14) 0.41 (1.4% of price) | annualised 20d 16.6%
Volume: 0.09x the 20-day average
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
US inventories, week ending 2026-12-04 (published the following Wednesday)
  Crude oil: 424.6 million barrels, +2.4 on the week (a build), 56% percentile over 52 weeks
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 111.40M | fund size: 3.17B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.10 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 90.30 (-0.2%), 50d 91.06 (-1.1%), 200d 94.01 (-4.2%); 50d below 200d
Momentum: RSI(14) 43.0 | MACD -0.335 vs signal -0.370 (histogram 0.036)
Returns: 1d +0.0% | 5d -0.0% | 1m -1.1% | 3m -3.2%
52-week range: 89.72 - 97.74 (now 4.7% of the way up)
Volatility: ATR(14) 0.41 (0.4% of price) | annualised 20d 6.6%
Volume: 0.04x the 20-day average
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
Three-year record: +6.8% a year | beta to the market 1.02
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
Share count change: 1 week: -0.3% (-40.67M) over 7d | 1 month: +0.5% (61.64M) over 31d
Shares outstanding: 148.97M | fund size: 13.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Options Whale Alert: $375K Bullish Long Call Opened on $HYG](https://www.moomoo.com/news/post/1007559110/options-whale-alert-375k-bullish-long-call-opened-on-hyg)  
  <sub>Moomoo, 16 hours ago</sub>  
  IsharesIboxx $ High Yield Corporate Bond Etf(HYG.US)$ closed down 0.03% at $76.10. A trader bought 5000 Mar 19, 2027 $76.00 calls to open a Long Call.
- [Is SoFi Stock a Buy, Sell, or Hold at Less Than Half Its Record High?](https://www.nasdaq.com/articles/sofi-stock-buy-sell-or-hold-less-half-its-record-high)  
  <sub>Nasdaq, 22 hours ago</sub>  
  Shares of financial services company SoFi Technologies (NASDAQ:SOFI) have ranged from $11.95 to $29.86 per share over the past year (as of Dec. 10).
- [What Retirees Give Up When They Trade Dividend Growth for Higher Bond Yields](https://www.google.com/goto?url=CAEStAEBxCJF1805xUuH4TDXwOw5HpfjgsHYZCs-N1QRmBjCnDjdVnFCwemDRvCMJM5BSjn3BtOspkbpknveEX0cTg5VkL65oigLaEFT3kadBDtuLWAglfoAlfMAZpLHnnpZ6L_62lN9yUY9gGSJhym4_3xHTZklkUxxP-j1e2UY4CAjcpGcxpx2HrxpSG75JxW2k14rvjdIn1CKE0yeXP6IyiWm-n_OT2Spb_mzGp_V0VHYDxZ366M&gsessionid=vK1GkmJN7m6iMPKPSlWspE3TSNGt3LhBXS3q24aPCtTGiqHu6xuzlg)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  LQD yields about 5% versus SCHD's roughly 3%, but bond coupons are legal obligations paid ahead of shareholders, while dividends can be cut anytime.
- [Notable ETF Inflow Detected - CGDG](https://www.google.com/goto?url=CAESfAHEIkXXHJyo3WiLEVyocz_zYypcWqf-EFFIupaaKMDzY81nmaQK1xw3GNNYNqkS0d3sgfwX6A5wt2kky3NFNdkrshFvfdBLh9nzV02nJWWASk2k57oBJReca3eesbouXjmyNiBEgVv65aX1V1jYSGudKwH6KROoGkE2lNs&gsessionid=vK1GkmJN7m6iMPKPSlWspE3TSNGt3LhBXS3q24aPCtTGiqHu6xuzlg)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the Capital Group Dividend...
- [Nuveen Credit Strategies Income Fund About To Put More Money In Your Pocket (JQC)](https://www.google.com/goto?url=CAESpQEBxCJF16jzZvQEwdnPNGZWyftXchzB79Ksu3_PRNa0_AldrYv5KAIIPqHjsJYf3fjopl3stD67BHd-rvuZokwzmO2mVsine-kxM_rA0YtgQGe9AFy9ysWQuY5q1ZqlzhWVG_YMQB8N19qCMlvG8EWC1-70Y2kQ6H4wsGULBZK40Pnkz4JqlSKb1T505VRSNfvERrfRPdchOcR2kjeTzmGOIkrI8pA&gsessionid=vK1GkmJN7m6iMPKPSlWspE3TSNGt3LhBXS3q24aPCtTGiqHu6xuzlg)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking at the universe of stocks we cover at Dividend Channel, on 12/15/26, Nuveen Credit Strategies Income Fund (Symbol: JQC) will trade ex-dividend,...
- [Cash Dividend On The Way From Rand Capital (RAND)](https://www.google.com/goto?url=CAESfwHEIkXX9u30LazY6UcxpKs6rG2RLEOwwCHxyb_LK54mON-Zl7kPat09v34S-0vgqhelvbDlTGNzslGVETfJjiHdh2186OSCbmVOZEfHsN8meIkhu7msV0RV_czp1drAFgjZ3VNpB4kjwqwwmmx6zJ28Vonya7aa0tjPzRSnL_8&gsessionid=vK1GkmJN7m6iMPKPSlWspE3TSNGt3LhBXS3q24aPCtTGiqHu6xuzlg)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking at the universe of stocks we cover at Dividend Channel, on 12/16/26, Rand Capital Corporation (Symbol: RAND) will trade ex-dividend,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.12 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 76.35 (-0.3%), 50d 76.84 (-0.9%), 200d 78.87 (-3.5%); 50d below 200d
Momentum: RSI(14) 39.1 | MACD -0.246 vs signal -0.248 (histogram 0.002)
Returns: 1d +0.0% | 5d -0.1% | 1m -1.1% | 3m -2.9%
52-week range: 75.95 - 81.18 (now 3.3% of the way up)
Volatility: ATR(14) 0.25 (0.3% of price) | annualised 20d 3.4%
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
Three-year record: +6.2% a year | beta to the market 0.58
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 195.60M | fund size: 14.89B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [When the S&P 500 Falls, Check the Other S&P 500](https://www.investing.com/analysis/when-the-sp-500-falls-check-the-other-sp-500-200693541)  
  <sub>Investing.com, 20 hours ago</sub>  
  Market Analysis by Nodir Umarov covering: Nasdaq 100, SPDR® S&P 500® ETF Trust, Gold Futures, United States 10-Year. Read Nodir Umarov's Market Analysis on...
- [2026 Market Recap | Wall Street Whipsaws, Brent Rallies 36%, and Bitcoin Plunges 47%](https://www.moomoo.com/community/feed/2026-market-recap-wall-street-whipsaws-brent-rallies-36-and-117787929542662)  
  <sub>Moomoo, 12 hours ago</sub>  
  U.S. stocks surged in the spring and sold off in the fall, leaving all three major indexes with modest gains by December 11. The swings were sharper b...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.88 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 91.23 (+0.7%), 50d 90.85 (+1.1%), 200d 93.05 (-1.3%); 50d below 200d
Momentum: RSI(14) 59.6 | MACD 0.194 vs signal 0.102 (histogram 0.092)
Returns: 1d -0.2% | 5d +1.1% | 1m +2.0% | 3m +1.3%
52-week range: 88.92 - 97.99 (now 32.6% of the way up)
Volatility: ATR(14) 0.46 (0.5% of price) | annualised 20d 6.8%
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
Three-year record: +3.0% a year | beta to the market 1.20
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 41.5% of open interest (6,314,309 contracts)
Change on the week: -2.0% of open interest
Crowding: 13% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 146.00M | fund size: 13.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Here Comes Santa Claus To Save The Tech Trade (SP500)](https://seekingalpha.com/article/4977921-here-comes-santa-claus-to-save-the-tech-trade)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  The bull case for technology stocks: Oracle's 80% cloud revenue growth may soothe AI funding fears despite negative $24.4 billion quarterly free cash flow.
- [Retesting The Correction Lows](https://seekingalpha.com/article/4977939-retesting-the-correction-lows)  
  <sub>Seeking Alpha, 39 minutes ago</sub>  
  The bull case for Oracle: cloud infrastructure revenue surged 146% and topped $10 billion, and its $638 billion backlog supports its AI thesis.
- [2027 Market Outlook: Why I’m Preparing For Another Lost Year](https://www.google.com/goto?url=CAESnwEBxCJF18DYYM8UWh6dSJ44G9jvkksiDhJD3E-VFCclNzxyOR2lFldEjntk0WKYBa5mE1_4txOSRqpYgGCApw2iFElrQ7WCj3pZuFh6bUGfubVx1XRyvA3geMc7zC_f6WC5zMfPo0hKkUSMVyXDTrt784y3khsnBKCCSpfJEaF9EzAtWLHQ2-T-7ei4o3P26LYaf5RswtZlK4yWdpetZRA&gsessionid=drVHyDe7Kfo-Ndz90fziMlfzmnJRr8QbbBoAtB9H7Y39vf7NKsVUsg)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  The bear case on the S&P 500: its 16.6x forward earnings multiple looks cheap, but earnings forecasts pose risks for a lost 2027.
- [Fast-Twitch Trading, Leverage And Liquidity Are Causing Extreme Volatility (SPY)](https://www.google.com/goto?url=CAESrgEBxCJF16Akatd-2W2OF27PgrZ7NnPWj6YqFpY3thtdW9383kityOqasJorZfwTJvXLP9Rud0RI4GGeW_LLkIaR6-skrn6PsPvE6DQJ51K9ZFXn332drkE2b2HIZDkijKyC1V6f-R6ll9vBwDJoRm2cb31NRtrNqyLlWaS2QFENy978Rgqj1xKG4ERYHVB2VMnYCOBlZSgqz1dMTv6tC8ehUdqrYv6I5IL9kU0Gf6Q&gsessionid=drVHyDe7Kfo-Ndz90fziMlfzmnJRr8QbbBoAtB9H7Y39vf7NKsVUsg)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  Markets face amplified swings from leverage, options and volatility-driven algorithms; liquidity growth slowed to 2.8%, leaving risk assets exposed.
- [WTI Oil Below $80/Barrel May Not Signal A Stock Market Rally For Next Year (SPY)](https://www.google.com/goto?url=CAESqwEBxCJF10A6jnAdxHBQ5F3moOOZsuEDLSuymPAmdYEm4YK8Gk6dgJ8GT5OhvkOIeK4jx2D8dV3oDjGvAQsJPStqkAVP4gjotIHzfjBfw0UYJlHMElseafUpokcZbJPOJ_UyQ8p7u5UsrsTwUmIfWVcGzhQEPnFi3CkEh_8ErW7FbNfL5yYmCUViP-G6_GT0drI16TdnpmKyP_6djTdIqic7hY-s2Y0mG4SpsqQ&gsessionid=drVHyDe7Kfo-Ndz90fziMlfzmnJRr8QbbBoAtB9H7Y39vf7NKsVUsg)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  I expect the S&P 500 to end 2027 at 6300, with a European natural gas crisis potentially destroying energy demand.
- [Glaukos (GKOS) Sees $285.1 Million in Net ETF Selling on Friday](https://www.google.com/goto?url=CAESngEBxCJF1-3L557957K-malV1EuY07Tm81o3-A-T4dxYo9vX8MrJdlV13TSTiwinnnR3dL_wlVWdjOPqlrAoWdtZUQZJwFhlESQwKdVM3W4x-5cwvQ9DHR-wnqRA5sTuKMUkoWb1XSACGQZhFQrXUFcTlos6mJ3tOqW-kjgNnKzUmGy6x_cvSGKps1XyjAR7yu8fP7YAa2mtvROXxK6iEA&gsessionid=drVHyDe7Kfo-Ndz90fziMlfzmnJRr8QbbBoAtB9H7Y39vf7NKsVUsg)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETFs sold a net $285.1 million of Glaukos (GKOS) in Friday's session, according to ETF flows data. More funds traded the other way — 19 ETFs were buying…
- [The Debt Ceiling Redux (SPY)](https://www.google.com/goto?url=CAESewHEIkXXgPwbtSGTSZ-MwyEuLSv6_Dh-90hdMXl2M_NG39xgcf_MshYCQeqwTnI_ocB2om1HAlEZeOjARJlFIekbvD7Vdp_SkGVUGgmH1i7r4nr-GnTKYCL-r53VDiBMLCBYwZPxwhntiTNJcAk0T9zqld4O3lAoBnBrKQ&gsessionid=drVHyDe7Kfo-Ndz90fziMlfzmnJRr8QbbBoAtB9H7Y39vf7NKsVUsg)  
  <sub>Seeking Alpha, 14 minutes ago</sub>  
  Congress keeps the government funded through March 19, 2027, but Treasury could hit the $41.1 trillion debt ceiling in January or February.
- [ETFs Are Net Sellers of Kymera Therapeutics (KYMR) on Dec. 11](https://www.google.com/goto?url=CAESnQEBxCJF14OGPfnSXkGs_WNefQy0mc0RgBfXm7OmRcNs_FJRx241DA8yHBpo11x1q1KPqRLDeOsLm09Y_v9JLfoBeBfsWxXIgvATgxDIHo_Kdgv3tQW0g7LlDi21YA1XPsAtDZQkmPQmjGRB-myD_GSYTFUaYtoxcDIXRCIMtSkzDvt7dNV_GjwERrqsB8eu3OLdxSp19N3WmKi3ff_t&gsessionid=drVHyDe7Kfo-Ndz90fziMlfzmnJRr8QbbBoAtB9H7Y39vf7NKsVUsg)  
  <sub>GuruFocus, 3 hours ago</sub>  
  IWM drove the move, shedding $246.8 million of Kymera Therapeutics (KYMR) on Friday, Dec. 11, as ETF activity left the stock with net selling of $216.0…
- [The Fed's Money Printer Is Back In Business (NYSEARCA:SPY)](https://www.google.com/goto?url=CAESjwEBxCJF18RhNigDeQD9FHzhH_F7kFhQ6hCSFMHF2q2MBhMSBWhnuGD5hrQ1sPS_naKJfgf0_adyPkO3Vt_41-YPkV0MHd56YkXYDw155e4fXhMrpP1_EJ0YPqnJSddu_chhOLd2pzWc6H2IdZXMYkVWLJjH5fNt7794QI_xYUxujFmAn47IXUCO9BWwHWkDWg&gsessionid=drVHyDe7Kfo-Ndz90fziMlfzmnJRr8QbbBoAtB9H7Y39vf7NKsVUsg)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Fed RMPs resume at $10 billion and may replenish bank reserves; a model estimates only $68 billion can be drained, versus about $700 billion in July 2025.
- [The Iran War Has Entered A New Phase, Is Your Portfolio Ready? (NYSEARCA:SPY)](https://www.google.com/goto?url=CAESmwEBxCJF11wzk8Bg0zaLol4rDRROjL8KnW14tIZPTbaShQ4jqsIjg4HJKPt-mrtlmDHLQ8gTZwL6unhgINAf8C86QzjVIFHviQStRj3wAXyfSsVCVsXntmsO_N8LHTd8-7G-aOWMcoomGpARi31Szu3FSwzGpGL1hPp_CT6kVqytHq-SmofpqJ3rjAhMzyEBl5O8EdfRR5la4WkDVA&gsessionid=drVHyDe7Kfo-Ndz90fziMlfzmnJRr8QbbBoAtB9H7Y39vf7NKsVUsg)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  The bull case for the S&P 500: rising earnings expectations and 4.9% Q3 productivity growth support stocks; Iran de-escalation could ease inflation.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 260.52 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 268.87 (-3.1%), 50d 274.10 (-5.0%), 200d 280.05 (-7.0%); 50d below 200d
Momentum: RSI(14) 35.8 | MACD -3.125 vs signal -2.054 (histogram -1.072)
Returns: 1d -0.2% | 5d -3.7% | 1m -6.1% | 3m -8.2%
52-week range: 239.61 - 305.09 (now 31.9% of the way up)
Volatility: ATR(14) 4.81 (1.8% of price) | annualised 20d 24.5%
Volume: 0.09x the 20-day average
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
Three-year record: +13.3% a year | beta to the market 1.28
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
Weighted price target: +15.2% above the current prices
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
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 6.7% of open interest (446,281 contracts)
Change on the week: +0.2% of open interest
Crowding: 90% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 281.05M | fund size: 73.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [What Retirees Give Up When They Trade Dividend Growth for Higher Bond Yields](https://247wallst.com/investing/2026/12/14/what-retirees-give-up-when-they-trade-dividend-growth-for-higher-bond-yields/)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  LQD yields about 5% versus SCHD's roughly 3%, but bond coupons are legal obligations paid ahead of shareholders, while dividends can be cut anytime.
- [Saba Capital Management, L.P. Adds to BlackRock TCP Capital Corp (TCPC) Stake with 2,568-Share Purchase](https://www.gurufocus.com/news/9256083/saba-capital-management-lp-adds-to-blackrock-tcp-capital-corp-tcpc-stake-with-2568share-purchase)  
  <sub>GuruFocus, 12 hours ago</sub>  
  In a current report generated on 2026-12-15, Saba Capital Management, L.P. (Trades, Portfolio) disclosed an incremental purchase of BlackRock TCP Capital…
- [Saba Capital Management, L.P. Adds 384,912 Shares of NEW GERMANY FUND INC (GF)](https://www.google.com/goto?url=CAESqgEBxCJF1305b5CtPeACtM7dUdawAeBSvSQtzgOnnsqmowC2Du6StSa26YoyS_p6qXWIkkDCKcl7UUW-qhpULlsRIDNCu2Lk4OSQlUrXrc_JQgk9CmgOd0k3yfxND1Q_QYO03sg3dbBT9rlHwz_gV_hPrSHcQkhmJRmLyWlQe3AzXHgm81Xa4PFihSH-s0iQ4HjcxbYSUHB7dM0twULKM_FglO2JJjkxfHX6CQ&gsessionid=r509rWTlUjw3B8_PTHoi-ziSR2jeMHRzXPC9pAhfoqlXSi50KmIoHQ)  
  <sub>GuruFocus, 14 hours ago</sub>  
  Saba Capital Management, L.P. (Trades, Portfolio) disclosed an addition of 384912 shares of NEW GERMANY FUND INC (GF) at a traded price o.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.88 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 103.51 (+0.4%), 50d 103.49 (+0.4%), 200d 106.55 (-2.5%); 50d below 200d
Momentum: RSI(14) 54.7 | MACD 0.037 vs signal -0.035 (histogram 0.073)
Returns: 1d -0.1% | 5d +0.6% | 1m +1.0% | 3m -0.6%
52-week range: 101.83 - 111.72 (now 20.7% of the way up)
Volatility: ATR(14) 0.47 (0.5% of price) | annualised 20d 5.5%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 293.50M | fund size: 30.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [S&P 500 Equal-Weight ETF Beats Cap-Weighted Rivals by 9 Points, a Rarity in 23 Years](https://finance.biggo.com/news/772d28c9-833a-4df4-b716-b38f0882ff52)  
  <sub>BigGo Finance, 4 hours ago</sub>  
  The average S&P 500 stock is on pace to beat the index by more than 5 percentage points this quarter, a margin seen only four times since 2003.…
- [Nvidia Lost $3 Trillion, But This S&P 500 ETF Came Out Ahead: What Investors Should Know](https://www.tradingview.com/news/benzinga:dfb464b3b094b:0-nvidia-lost-3-trillion-but-this-s-p-500-etf-came-out-ahead-what-investors-should-know/)  
  <sub>TradingView, 20 hours ago</sub>  
  The Invesco S&P 500 Equal Weight ETF (NYSE:RSP) has outperformed its traditional market-cap-weighted counterpart during the recent technology selloff,...
- [Vanguard's Top Economist Told the WSJ You May Be "Sitting on Too Much Risk." Here's the 5-Minute Check](https://www.google.com/goto?url=CAESyQEBxCJF12d0OXGbQ3YNL1q47K6TZoQHbkKD5WhcsDIOkSSxiMaPipeaKWLNj6dm8F_y6c03vI3naf9CyP7dMtNB9pPSUl4wKN8mTKof-rh16s38-FVj0-_tTeZibRvMBTKFFyESZ9xKlYbHEvpfo7EzwZyXZMJHSEnKw5uNU7XSq4aLWuGDGCOefMFyMJyWZjVfwxkivskX9E86GDCCfpSrZLtRGPAJxuykArUDEk4S_RfJRDlJdz2GWPFXUPGrpWTTuwu2J8bGFo4&gsessionid=3yjubBgh9NtvSdF7Tc2A7S-GXVxCOb0N5nPbrg-QBfpXEx8XZfYh4Q)  
  <sub>24/7 Wall St., 5 hours ago</sub>  
  If you own both the Vanguard S&P 500 ETF (NYSEARCA:VOO) and the Invesco QQQ Trust (NASDAQ:QQQ), you own the same seven companies twice. 7 of VOO's top 10...
- [Retesting The Correction Lows](https://www.google.com/goto?url=CAESgQEBxCJF1zmgTv1ZzyPqhB_8SrAi9iehE70pXfrvaIlZ1Ky9H0owBbw0jgwM_RAHdmttHpDRcbJZXKooYK3JGxFNp4CDHZ7lJFDa10f41cdplkz39abULAhCeY4-XagqNmTAQhb3J_zwQeiwgM-0gmEdqFDlVBEC2CMn7iblGUzn9I8&gsessionid=3yjubBgh9NtvSdF7Tc2A7S-GXVxCOb0N5nPbrg-QBfpXEx8XZfYh4Q)  
  <sub>Seeking Alpha, 38 minutes ago</sub>  
  The bull case for Oracle: cloud infrastructure revenue surged 146% and topped $10 billion, and its $638 billion backlog supports its AI thesis.
- [The Stock Market Is on Track to Do Something This Quarter That Happened in Only 4 Others in the Last 23 Years. History Says What Happened Next.](https://www.google.com/goto?url=CAESnwIBxCJF12bbXJooxmsW3nysmGuNDLw7EmhJTQoTbBQzS6lZmCJKFexUZW54H-6Rc5SH6NE8OtudD6kFLVLwJFMIrtKJDtYQ8ahVwKoCqQfcENxT8FCRThovJxMg8SnJKChF8EjLIKbdovAZsiJ1Yja1ouLszuHLWAIPl45Qi5e2AGBXO3IjCtHYeODu5qby6Pp_SiYoOPwurv2x0rtJuvJ46k0rFPiLRAwNaYo2Dbqj-LCpOnl6R0wbMAQO7Msy0WdVOmEKEYInn0TxsEk11sZWP7bPO_drT28XfobvMYACM07FPDaHlSwRxqLBkIov3KovHsme7Ac0R2voc9Ruperi8F7UKsQemH_dOO13j0SkS1G6RYk3-XiJjuL2AIYujA&gsessionid=3yjubBgh9NtvSdF7Tc2A7S-GXVxCOb0N5nPbrg-QBfpXEx8XZfYh4Q)  
  <sub>The Globe and Mail, 6 hours ago</sub>  
  Through Dec. 11, an equal-weight S&P 500 fund was beating the index by more than 9 percentage points this quarter. The S&P 500 was higher a year after each...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 210.32 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 215.27 (-2.3%), 50d 216.26 (-2.7%), 200d 210.25 (+0.0%); 50d above 200d
Momentum: RSI(14) 37.1 | MACD -1.176 vs signal -0.290 (histogram -0.886)
Returns: 1d +0.0% | 5d -3.4% | 1m -4.9% | 3m -0.9%
52-week range: 188.07 - 223.33 (now 63.1% of the way up)
Volatility: ATR(14) 3.01 (1.4% of price) | annualised 20d 19.0%
Volume: 0.08x the 20-day average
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
Three-year record: +13.5% a year | beta to the market 0.75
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
Weighted price target: -1.8% above the current prices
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
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 10.6% of open interest (2,156,509 contracts)
Change on the week: +1.3% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 155.55M | fund size: 32.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XRP ETFs Are on Track for Their Worst Month Ever After a Brutal December Slide](https://beincrypto.com/xrp-etfs-worst-month-record-outflows/)  
  <sub>BeInCrypto, 23 hours ago</sub>  
  XRP ETFs are heading for their worst month on record as XRP sinks 26%. Bitcoin and Ethereum funds also see outflows.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.44 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 81.38 (+0.1%), 50d 81.37 (+0.1%), 200d 81.88 (-0.5%); 50d below 200d
Momentum: RSI(14) 54.2 | MACD -0.007 vs signal -0.022 (histogram 0.015)
Returns: 1d -0.0% | 5d +0.2% | 1m +0.3% | 3m +0.2%
52-week range: 81.05 - 83.18 (now 18.3% of the way up)
Volatility: ATR(14) 0.12 (0.1% of price) | annualised 20d 2.3%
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
Three-year record: +3.8% a year | beta to the market 0.27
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
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 28.3% of open interest (3,976,329 contracts)
Change on the week: +1.0% of open interest
Crowding: 92% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 209.30M | fund size: 17.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Cathie Wood Sold $5.26M in Nvidia Stock. Here’s What She Bought on the Same Day](https://www.tipranks.com/news/cathie-wood-sells-nvidia-stock-buys-crsp-and-arct)  
  <sub>TipRanks, 3 hours ago</sub>  
  On Monday, Cathie Wood's ARK Invest sold 42518 shares of Nvidia ($NVDA) through its flagship ARK Innovation ETF ($ARKK), worth about $5.26 million based on...
- [Your S&P 500 Fund Already Owns the AI Leaders – Keep Any Extra Bet Small](https://www.moneycrashers.com/ai-stock-exposure/)  
  <sub>Money Crashers, 23 hours ago</sub>  
  If you own an S&P 500 index fund, the companies best placed to profit from artificial intelligence are already among its biggest holdings.
- [TIP Customized Taiwan Select High Dividend Index Rebal Preview: 8 Changes; US$10.6bn Trade](https://www.google.com/goto?url=CAEStwEBxCJF11LD9LyhlnB7WF1broH5ocyTR_tZED1N14bX3kmYMl1zbIwDbJedAtxRuWtwJoj8ADIcxGX84YZ3pnZo296amwlXDb0QaMGEua0b6BP2wtVza_6x85LhyAru-qQB0EPbA404_NESXFu8GkSqA2rl8oYRrZOKmYyxoLZE-0_FXHDD4HKA6mDJNTE-yRHRV_nAv2Kix1NQpGX0dtRj3XG81ZNZG3ds35XvyC4fqBk7o790Md8&gsessionid=8stPOzZAB3zkaThXNe_57Xad7dMBjAgHOGj1Vu9snM3HD0o-8EpKVQ)  
  <sub>Smartkarma, 17 hours ago</sub>  
  The TIP Taiwan Select High Dividend ETF (00919 TW) tracks the TIP Customized Taiwan Select High Dividend Index and has an AUM of TWD 552bn (US$16.7bn). We.
- [IONQ vs. QBTS: Which Quantum Computing Stock Offers 200%+ Upside Heading Into 2027?](https://www.google.com/goto?url=CAESpwEBxCJF1zigJsU4SVz6Y2nHNH4SrCk1F-fH2zdE38ML-2D2XMtRrEp9mSO3Qv2kYTz1PBEwifZ5ArZChFEa7f29XJTh88tyxn4MjjSr3lym5_HUddrv8B0cIq4KLpEFT2NYbx4z4w0N3FPH7CRJEdCN_Byq8smg-8inlt7EA_YLQe_zZVnEMQmCAvHoTsfd_aGK1O59QootwPFFQcVCWh53bOF53ZS1Aw&gsessionid=8stPOzZAB3zkaThXNe_57Xad7dMBjAgHOGj1Vu9snM3HD0o-8EpKVQ)  
  <sub>TipRanks, 3 hours ago</sub>  
  Quantum computing stocks have seen sharp swings over the past year. As investors look toward 2027, D-Wave Quantum ($QBTS) and IonQ ($IONQ) offer different...
- [BP Stock (BP) Leaks Despite Plans to Restart $2B Share Buybacks on Higher Prices](https://www.google.com/goto?url=CAESpgEBxCJF1wRNgMAxnn4sxs_FssLxANjDlHSVCStGIn9-zWJjD2rOEO3bd6ZMwuGU7CwRENS7R8pl416C3e1jPrNjkwcOzT8_z_Zx-5GQQC7g3DN8yFMghpvB9_xnle72_8wWKVkk4RGLAvWCpdDSX7f-HT1CEDf2vaslxec4cnKsKNAxL4WMeKx8IZLXKPw0UJnIvJxk7Dd5RTzDrF5uMGdk2M8IydDd&gsessionid=8stPOzZAB3zkaThXNe_57Xad7dMBjAgHOGj1Vu9snM3HD0o-8EpKVQ)  
  <sub>TipRanks, 6 minutes ago</sub>  
  Shares in oil giant BP ($BP) were 3% lower in pre-market trading today despite announcing that it plans to restart share buybacks as soon as next year if...
- [Oracle Stock Pops 4% on Q2 Revenue and Profit Beat Even as a U.S. Export Rule Cuts Backlog by $26 Billion](https://www.google.com/goto?url=CAESwAEBxCJF172ZzN3XiGp0Rjg2aou4z4gvt_iCb5E6Jsc58fLzaPF4PfAkz5SN0A4c5OkPgsaeyCx4Itj5a9UEDiEMxKOdriKimNB4QB6wIyq795WFM5xDsey0jIne9uWQvTFYb-6CRft2X13B-CH0qV_si0BzG7_pmEF8VrvVQ4PAWoOcy-ggB6kZ-GvuTsuBqLgQly4D_iIQmHrWoyLs22PVox2p1nfH5XTen-W_Czfov4kULoArCKPc-BSY8r8CoK8&gsessionid=8stPOzZAB3zkaThXNe_57Xad7dMBjAgHOGj1Vu9snM3HD0o-8EpKVQ)  
  <sub>TipRanks, 2 hours ago</sub>  
  Shares of enterprise software maker Oracle ($ORCL) popped about 4% in pre-market trading today after the company posted Fiscal second-quarter revenue and...
- [Nvidia Gives Amazon Up to a Year to Pay for AI Chips. Here’s What Investors Should Know](https://www.google.com/goto?url=CAESrgEBxCJF15XibvcH8K0_lGOOgG8CL5UvukBPior_xSmuTyYWfMUqZxOEYwYwGC10UdMH_WusG-GLHxBtqKePO9KC2JFt6ybSNJXn9Xiv38FlZYFZ92t0erbcGCIIdd4hnT-P8bbgX1Ko9FoBK5F9hV7r3kYwDMtebhVuuQkB3WTizccO0ccEL-hEb8zWj0F0My9qzQTNf0Zl3HYe-XMGGiDcjHYBg9HBzlYpG5ZZzU8&gsessionid=8stPOzZAB3zkaThXNe_57Xad7dMBjAgHOGj1Vu9snM3HD0o-8EpKVQ)  
  <sub>TipRanks, 4 hours ago</sub>  
  Nvidia ($NVDA) has given Amazon ($AMZN) nearly a year to pay for tens of billions of dollars' worth of its advanced AI chips, according to the Financial...
- [Options Volatility and Implied Earnings Moves Today, December 15, 2026](https://www.google.com/goto?url=CAESnQEBxCJF1z7hd2ucpCJg0nHIJZ245a5zyObk_dSiN34_n7ukih9sumO6g18xDz-4GJ5j57wYTuFBM2p7d5FlimPUto31XbinmI1RHDBu7PJtb4m78rM3zCFs70GpOBEfYnc68L8_XzRGfnmchx9ieUKKo-ReoqI24BbHzUF-ESoezJPuHPU2OG9VTTj77PfibCGLopmS9KDABFZuXFMO&gsessionid=8stPOzZAB3zkaThXNe_57Xad7dMBjAgHOGj1Vu9snM3HD0o-8EpKVQ)  
  <sub>TipRanks, 3 hours ago</sub>  
  Today, several major companies are expected to report earnings: HEICO (HEI), Heico Cp Cl A (HEI.A), Nordson (NDSN), Worthington Industries (WOR),...
- [Microsoft (MSFT) Lands Key Role in $42.5 Million Quantum Computing Project](https://www.google.com/goto?url=CAESoAEBxCJF185mAKlZJFebK0fafuU_76TgMBIyE72TPNsFqWE7wlVNII9UyVAQLxyWNk8NX7Rpp3ANg2ff9s3PHPpXDhFa-B0d4WBWxXLhUK1g3iEgbU_knp0uEEddCbdYa6HsrwsaJ-QlL2aYMmAL4bVtjj8W_2upyfVdQ9HltVFMMMN_cYTlg_4Kmfr0rIs6AqOYm494cg_EIv4YnUg3IOS2&gsessionid=8stPOzZAB3zkaThXNe_57Xad7dMBjAgHOGj1Vu9snM3HD0o-8EpKVQ)  
  <sub>TipRanks, 4 hours ago</sub>  
  Microsoft Corporation ($MSFT) is expanding its reach in quantum computing through a new partnership with the University of New Mexico (UNM).
- [Ying Han Technology Announces 2026 Capital Increase at NT$18 a Share](https://www.google.com/goto?url=CAESsgEBxCJF19ln70DtGcApX6MqwQGsG4JT2Zn1Aph9A4ZbkEPuVudMOUeCdAYwdqGHu_aPFD9E73Znip_F8eU33tjnPNm5Gsr1XZ6kzMr0kgP1tAs7EgopcFCspM7igwP08koyAF7JkFOYZV2ZhVQktFSrx27A78CH9Q4FlkjxH2NniRZSOIE1wqwItuFGSGTMGddCl7AcdH_xpKWHQJ--fL9Jx-dUZygCTGeWM5C81s003jsz&gsessionid=8stPOzZAB3zkaThXNe_57Xad7dMBjAgHOGj1Vu9snM3HD0o-8EpKVQ)  
  <sub>TipRanks, 2 hours ago</sub>  
  Ying Han Technology Co., Ltd. ( ($TW:4562) ) has provided an update. Ying Han Technology announced Dec. 15, 2026, a cash capital increase of 13050000 common...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 105.02 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 104.93 (+0.1%), 50d 105.27 (-0.2%), 200d 107.99 (-2.7%); 50d below 200d
Momentum: RSI(14) 50.2 | MACD -0.152 vs signal -0.215 (histogram 0.062)
Returns: 1d -0.1% | 5d +0.7% | 1m +0.4% | 3m -0.3%
52-week range: 103.90 - 111.88 (now 14.1% of the way up)
Volatility: ATR(14) 0.38 (0.4% of price) | annualised 20d 6.1%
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
Three-year record: +3.3% a year | beta to the market 0.78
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 41.5% of open interest (6,314,309 contracts)
Change on the week: -2.0% of open interest
Crowding: 13% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 177.70M | fund size: 18.66B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 82.02 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 80.98 (+1.3%), 50d 80.53 (+1.8%), 200d 83.47 (-1.7%); 50d below 200d
Momentum: RSI(14) 58.8 | MACD 0.285 vs signal 0.126 (histogram 0.159)
Returns: 1d -0.4% | 5d +2.0% | 1m +3.3% | 3m +1.4%
52-week range: 77.11 - 90.82 (now 35.8% of the way up)
Volatility: ATR(14) 0.74 (0.9% of price) | annualised 20d 12.2%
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
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 36.0% of open interest (2,471,167 contracts)
Change on the week: -0.5% of open interest
Crowding: 35% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 109.70M | fund size: 9.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Dollar Breakout Above 106? These ETFs Could Benefit From a Hawkish Fed and a Stronger Greenback in 2027](https://www.tradingview.com/news/benzinga:44867afa9094b:0-dollar-breakout-above-106-these-etfs-could-benefit-from-a-hawkish-fed-and-a-stronger-greenback-in-2027/)  
  <sub>TradingView, 22 hours ago</sub>  
  The U.S. dollar is approaching a key technical milestone, with shares of the Invesco DB U.S. Dollar Index Bullish Fund (NYSE:UUP) trading slightly higher...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.31 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 29.89 (+1.4%), 50d 29.39 (+3.1%), 200d 28.33 (+7.0%); 50d above 200d
Momentum: RSI(14) 73.1 | MACD 0.259 vs signal 0.240 (histogram 0.019)
Returns: 1d +0.0% | 5d +1.2% | 1m +2.7% | 3m +6.7%
52-week range: 26.47 - 30.31 (now 100.0% of the way up)
Volatility: ATR(14) 0.13 (0.4% of price) | annualised 20d 5.8%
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
Contract: USD INDEX - ICE FUTURES U.S. (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 7.1% of open interest (53,106 contracts)
Change on the week: -4.2% of open interest
Crowding: 55% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.8% (-3.90M) over 7d | 1 month: -2.0% (-9.76M) over 31d
Shares outstanding: 16.08M | fund size: 487.52M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wrapped Vanguard FTSE Europe ETF Tokenized ETF (xStock): Funding, Investors, Team and Key Events](https://cryptorank.io/price/wrapped-vanguard-ftse-europe-etf-tokenized-etf-xstock)  
  <sub>CryptoRank, 6 hours ago</sub>  
  Wrapped Vanguard FTSE Europe ETF Tokenized ETF (xStock) project overview: total raised, funding rounds, investors, team, airdrop activity and key events.
- [Eurozone Industrial Production Up In October, But Is It Sustainable?](https://seekingalpha.com/article/4977903-eurozone-industrial-production-up-in-october-is-it-sustainable?source=feed_tag_us)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Eurozone production data for October shows that a small positive growth print masks large differences in country performance. The large 3.2% drop in German...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 83.08 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 85.29 (-2.6%), 50d 86.59 (-4.1%), 200d 87.59 (-5.1%); 50d below 200d
Momentum: RSI(14) 35.0 | MACD -0.787 vs signal -0.538 (histogram -0.249)
Returns: 1d -0.4% | 5d -4.3% | 1m -6.7% | 3m -6.3%
52-week range: 79.18 - 93.19 (now 27.8% of the way up)
Volatility: ATR(14) 1.08 (1.3% of price) | annualised 20d 19.6%
Volume: 0.04x the 20-day average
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
Three-year record: +13.9% a year | beta to the market 0.85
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
Ratings by weight: buy 83.8% | hold 16.2% | sell 0.0% (mean 2.08 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +32.1% above the current prices
Holdings read: ASML.AS, ROP.SW, SHEL.L, NOVN.SW, HSBA.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 4.1% of open interest (514,869 contracts)
Change on the week: +0.0% of open interest
Crowding: 90% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 282.09M | fund size: 23.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [TSMC and Samsung Top This Emerging Markets ETF. It Also Adds $6,000 of Treasury Exposure to Every $10,000 Invested](https://finance.yahoo.com/markets/stocks/articles/tsmc-samsung-top-emerging-markets-153311521.html)  
  <sub>Yahoo Finance, 23 hours ago</sub>  
  A little-known WisdomTree fund holds the same chip giants as the popular IEMG, then layers on a twist that most emerging markets investors never see.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.22 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 53.57 (-2.5%), 50d 55.83 (-6.5%), 200d 57.87 (-9.8%); 50d below 200d
Momentum: RSI(14) 38.5 | MACD -0.813 vs signal -0.749 (histogram -0.064)
Returns: 1d -0.4% | 5d -3.0% | 1m -7.4% | 3m -11.8%
52-week range: 50.62 - 61.44 (now 14.8% of the way up)
Volatility: ATR(14) 0.95 (1.8% of price) | annualised 20d 32.6%
Volume: 0.08x the 20-day average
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
Three-year record: +12.6% a year | beta to the market 0.77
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
Weighted price target: +71.5% above the current prices
Holdings read: 2330.TW, 0700.HK, 9988.HK, 2454.TW, 00939
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EM INDEX - ICE FUTURES U.S. (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 0.3% of open interest (1,107,675 contracts)
Change on the week: +2.8% of open interest
Crowding: 20% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 1.42B | fund size: 74.05B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 69.60 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 68.73 (+1.3%), 50d 76.70 (-9.3%), 200d 88.31 (-21.2%); 50d below 200d
Momentum: RSI(14) 43.1 | MACD -1.932 vs signal -2.553 (histogram 0.621)
Returns: 1d +1.2% | 5d +1.4% | 1m -5.6% | 3m -25.5%
52-week range: 64.56 - 102.94 (now 13.1% of the way up)
Volatility: ATR(14) 1.84 (2.6% of price) | annualised 20d 32.1%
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
Three-year record: +12.1% a year | beta to the market 0.13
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
Weighted price target: +65.2% above the current prices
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
Share count change: 1 week: +0.4% (2.37M) over 7d | 1 month: -11.0% (-65.28M) over 31d
Shares outstanding: 7.61M | fund size: 529.71M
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 110.96 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 109.37 (+1.5%), 50d 113.89 (-2.6%), 200d 121.63 (-8.8%); 50d below 200d
Momentum: RSI(14) 48.8 | MACD -0.425 vs signal -0.890 (histogram 0.465)
Returns: 1d -0.6% | 5d -2.4% | 1m -1.3% | 3m -10.0%
52-week range: 101.51 - 137.69 (now 26.1% of the way up)
Volatility: ATR(14) 2.57 (2.3% of price) | annualised 20d 36.6%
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
Three-year record: +28.5% a year | beta to the market 0.90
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
Weighted price target: +20.5% above the current prices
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
Shares outstanding: 2.55M | fund size: 282.95M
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.72 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 41.07 (-5.7%), 50d 42.76 (-9.4%), 200d 41.04 (-5.6%); 50d above 200d
Momentum: RSI(14) 32.2 | MACD -0.936 vs signal -0.726 (histogram -0.210)
Returns: 1d -1.9% | 5d -6.2% | 1m -12.2% | 3m -12.3%
52-week range: 34.27 - 45.76 (now 38.8% of the way up)
Volatility: ATR(14) 0.84 (2.2% of price) | annualised 20d 34.3%
Volume: 0.30x the 20-day average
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
Ratings by weight: buy 63.4% | hold 36.6% | sell 0.0% (mean 2.18 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.7% above the current prices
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
Share count change: 1 week: +4.9% (57.73M) over 7d | 1 month: +37.2% (336.82M) over 31d
Shares outstanding: 32.10M | fund size: 1.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 1 headline(s), none naming EPOL)

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.17 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 27.77 (-5.7%), 50d 28.55 (-8.3%), 200d 28.86 (-9.3%); 50d below 200d
Momentum: RSI(14) 27.1 | MACD -0.400 vs signal -0.241 (histogram -0.159)
Returns: 1d -2.2% | 5d -8.0% | 1m -10.0% | 3m -8.1%
52-week range: 25.58 - 30.43 (now 12.3% of the way up)
Volatility: ATR(14) 0.44 (1.7% of price) | annualised 20d 23.0%
Volume: 0.09x the 20-day average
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
Three-year record: +10.0% a year | beta to the market 0.96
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 63.60M | fund size: 1.66B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Brazil, Canada and Mexico to form group to oppose Trump influence - BBG](https://seekingalpha.com/news/4682555-brazil-canada-and-mexico-to-form-group-to-oppose-trump-influence-bbg)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Brazil, Canada and Mexico plan annual talks on trade and organized crime to counter Trump's influence in the Americas, Bloomberg reports.
- [World Markets Watchlist: December 14, 2026](https://etfdb.com/china-insights-content-hub/world-markets-watchlist-december-14-2026/)  
  <sub>ETF Database, 17 hours ago</sub>  
  Our global markets watchlist tracks nine prominent indexes from economies around the world. The list includes the S&P 500 from the U.S..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.20 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 57.44 (-2.2%), 50d 59.13 (-5.0%), 200d 58.69 (-4.2%); 50d above 200d
Momentum: RSI(14) 36.5 | MACD -0.599 vs signal -0.499 (histogram -0.100)
Returns: 1d -0.2% | 5d -4.3% | 1m -6.5% | 3m -6.1%
52-week range: 52.81 - 62.64 (now 34.5% of the way up)
Volatility: ATR(14) 0.88 (1.6% of price) | annualised 20d 22.4%
Volume: 0.05x the 20-day average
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
Three-year record: +19.7% a year | beta to the market 0.71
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
Weighted price target: +13.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 48.40 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 50.61 (-4.4%), 50d 51.20 (-5.5%), 200d 51.25 (-5.6%); 50d below 200d
Momentum: RSI(14) 32.5 | MACD -0.452 vs signal -0.200 (histogram -0.252)
Returns: 1d -1.7% | 5d -7.0% | 1m -8.1% | 3m -5.2%
52-week range: 46.79 - 54.72 (now 20.4% of the way up)
Volatility: ATR(14) 0.80 (1.7% of price) | annualised 20d 24.1%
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
Three-year record: +13.5% a year | beta to the market 1.10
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.92 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 7.65M | fund size: 370.30M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Europe indexes slip as investors brace for central bank interest rate decisions (EUR:USD)](https://seekingalpha.com/news/4682434-europe-indexes-slip-as-investors-brace-for-central-bank-interest-rate-decisions)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  European shares were mixed, with the Stoxx 600 down 0.25% at 645.2. The U.S..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.24 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 40.26 (-2.5%), 50d 41.20 (-4.8%), 200d 41.84 (-6.2%); 50d below 200d
Momentum: RSI(14) 35.1 | MACD -0.529 vs signal -0.423 (histogram -0.107)
Returns: 1d +0.1% | 5d -4.0% | 1m -8.5% | 3m -7.5%
52-week range: 38.08 - 44.59 (now 17.7% of the way up)
Volatility: ATR(14) 0.58 (1.5% of price) | annualised 20d 21.2%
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
Three-year record: +13.0% a year | beta to the market 0.90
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
Weighted price target: +25.1% above the current prices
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
Shares outstanding: 79.50M | fund size: 3.12B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.24 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 55.34 (-3.8%), 50d 56.18 (-5.2%), 200d 58.16 (-8.5%); 50d below 200d
Momentum: RSI(14) 35.6 | MACD -0.627 vs signal -0.455 (histogram -0.172)
Returns: 1d -1.9% | 5d -5.1% | 1m -8.7% | 3m -12.1%
52-week range: 50.70 - 63.35 (now 20.1% of the way up)
Volatility: ATR(14) 0.91 (1.7% of price) | annualised 20d 23.2%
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
Three-year record: +21.8% a year | beta to the market 0.89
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
Weighted price target: +23.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 8.55M | fund size: 455.20M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Asia stocks slip as China macro data disappoints; markets eye G20 summit and major rate decisions](https://seekingalpha.com/news/4682405-asia-stocks-slip-as-china-macro-data-disappoints-markets-eye-g20-summit-and-major-rate-decisions)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Asian equity markets retreated on Tuesday as weaker-than-expected Chinese economic data, caution around the G20 Summit, and expectations for global interest...
- [World Markets Watchlist: December 14, 2026](https://seekingalpha.com/article/4977811-world-markets-watchlist-december-14-2026?feed_item_type=article)  
  <sub>Seeking Alpha, 14 hours ago</sub>  
  Through December 14, 2026, six of the nine indexes on our watchlist remain in positive territory.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 85.82 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 88.38 (-2.9%), 50d 91.82 (-6.5%), 200d 91.87 (-6.6%); 50d below 200d
Momentum: RSI(14) 36.7 | MACD -1.154 vs signal -0.975 (histogram -0.180)
Returns: 1d -0.6% | 5d -4.3% | 1m -6.5% | 3m -11.5%
52-week range: 79.74 - 99.32 (now 31.1% of the way up)
Volatility: ATR(14) 1.55 (1.8% of price) | annualised 20d 28.4%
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
Contract: NIKKEI STOCK AVERAGE YEN DENOM - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 5.7% of open interest (32,418 contracts)
Change on the week: -0.8% of open interest
Crowding: 8% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 227.85M | fund size: 19.56B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.86 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 62.98 (-3.4%), 50d 63.02 (-3.4%), 200d 61.93 (-1.7%); 50d above 200d
Momentum: RSI(14) 34.4 | MACD -0.522 vs signal -0.172 (histogram -0.350)
Returns: 1d -0.3% | 5d -4.3% | 1m -6.1% | 3m +1.3%
52-week range: 56.31 - 66.56 (now 44.4% of the way up)
Volatility: ATR(14) 0.76 (1.3% of price) | annualised 20d 17.3%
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
Weighted price target: +5.3% above the current prices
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.39 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 60.66 (-2.1%), 50d 63.33 (-6.2%), 200d 65.00 (-8.6%); 50d below 200d
Momentum: RSI(14) 38.0 | MACD -1.055 vs signal -1.019 (histogram -0.036)
Returns: 1d +0.3% | 5d -3.6% | 1m -8.3% | 3m -10.3%
52-week range: 55.33 - 71.61 (now 24.9% of the way up)
Volatility: ATR(14) 1.03 (1.7% of price) | annualised 20d 28.5%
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
Three-year record: +14.8% a year | beta to the market 1.11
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.54 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +55.6% above the current prices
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
Shares outstanding: 5.55M | fund size: 329.61M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.53 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 56.72 (-3.9%), 50d 57.61 (-5.3%), 200d 58.15 (-6.2%); 50d below 200d
Momentum: RSI(14) 33.2 | MACD -0.708 vs signal -0.467 (histogram -0.242)
Returns: 1d -0.9% | 5d -5.2% | 1m -8.8% | 3m -10.4%
52-week range: 51.63 - 63.23 (now 25.0% of the way up)
Volatility: ATR(14) 0.91 (1.7% of price) | annualised 20d 20.8%
Volume: 0.06x the 20-day average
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
Three-year record: +25.9% a year | beta to the market 0.80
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
Weighted price target: +15.7% above the current prices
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
Shares outstanding: 37.35M | fund size: 2.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [OKX Halts Tokenized ETF Perpetuals Trading and Liquidations for Dividend Adjustments](https://www.ccn.com/news/crypto/okx-halts-ewt-ewy-etf-perpetuals/)  
  <sub>CCN.com, 1 hour ago</sub>  
  OKX paused trading and liquidations on EWT and EWY perpetual futures while it processed year-end distributions for the Taiwan and South Korea ETFs.
- [Why TSMC stock is plunging as Taiwan’s market loses over 1,000 points](https://invezz.com/au/news/2026/12/15/why-tsmc-stock-is-plunging-as-taiwans-market-loses-over-1000-points/)  
  <sub>Invezz, 8 hours ago</sub>  
  Taiwan Semiconductor Manufacturing Company (TSMC) stock fell below NT$2,000 on Tuesday as renewed selling in technology stocks dragged Taiwan's benchmark...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.83 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 85.78 (-16.3%), 50d 96.79 (-25.8%), 200d 96.11 (-25.3%); 50d above 200d
Momentum: RSI(14) 32.1 | MACD -4.489 vs signal -3.692 (histogram -0.797)
Returns: 1d -10.8% | 5d -16.5% | 1m -26.2% | 3m -33.7%
52-week range: 60.03 - 118.00 (now 20.4% of the way up)
Volatility: ATR(14) 4.66 (6.5% of price) | annualised 20d 99.8%
Volume: 0.19x the 20-day average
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
Three-year record: +27.1% a year | beta to the market 1.42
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
Weighted price target: +77.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 85.00M | fund size: 6.11B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Cool U.K. Jobs Market Questions Need For 2027 Rate Hikes](https://seekingalpha.com/article/4977884-cool-uk-jobs-market-questions-need-2027-rate-hikes)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  The central message from today's UK jobs report is that wage growth is not currently of concern for the Bank of England.
- [CEMT.HA interactive stock chart | iShsIV-MSCI Eur.M-C E.W.U.ETF R stock](https://au.finance.yahoo.com/chart/CEMT.HA)  
  <sub>Yahoo Finance Australia, 23 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 45.18 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 46.56 (-3.0%), 50d 47.10 (-4.1%), 200d 47.00 (-3.9%); 50d above 200d
Momentum: RSI(14) 35.8 | MACD -0.224 vs signal -0.083 (histogram -0.140)
Returns: 1d -1.7% | 5d -5.5% | 1m -5.8% | 3m -4.8%
52-week range: 42.73 - 49.39 (now 36.8% of the way up)
Volatility: ATR(14) 0.65 (1.4% of price) | annualised 20d 19.9%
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
Three-year record: +16.9% a year | beta to the market 0.68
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
Weighted price target: +21.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 67.80M | fund size: 3.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Brazil, Canada and Mexico to form group to oppose Trump influence - BBG](https://seekingalpha.com/news/4682555-brazil-canada-and-mexico-to-form-group-to-oppose-trump-influence-bbg)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Brazil, Canada and Mexico plan annual talks on trade and organized crime to counter Trump's influence in the Americas, Bloomberg reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 68.30 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 72.42 (-5.7%), 50d 73.98 (-7.7%), 200d 75.47 (-9.5%); 50d below 200d
Momentum: RSI(14) 28.9 | MACD -1.340 vs signal -0.884 (histogram -0.456)
Returns: 1d -1.9% | 5d -5.1% | 1m -11.4% | 3m -6.3%
52-week range: 67.45 - 81.23 (now 6.2% of the way up)
Volatility: ATR(14) 1.45 (2.1% of price) | annualised 20d 24.6%
Volume: 0.08x the 20-day average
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
Three-year record: +6.9% a year | beta to the market 0.86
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.09 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +21.0% above the current prices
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
Shares outstanding: 18.90M | fund size: 1.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [OKX Halts Tokenized ETF Perpetuals Trading and Liquidations for Dividend Adjustments](https://www.ccn.com/news/crypto/okx-halts-ewt-ewy-etf-perpetuals/)  
  <sub>CCN.com, 1 hour ago</sub>  
  OKX paused trading and liquidations on EWT and EWY perpetual futures while it processed year-end distributions for the Taiwan and South Korea ETFs.
- [Should First Trust Rising Dividend Achievers ETF (RDVY) Be on Your Investing Radar?](https://ca.finance.yahoo.com/news/first-trust-rising-dividend-achievers-102002652.html)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Looking for broad exposure to the Large Cap Value segment of the US equity market? You should consider the First Trust Rising Dividend Achievers ETF (RDVY),...
- [Is WisdomTree Emerging Markets High Dividend ETF (DEM) a Strong ETF Right Now?](https://www.google.com/goto?url=CAESlQEBxCJF13158zxB6sj7GwSWJhiSuUHp9XpJP7ebIeqIE4EPDJsMNGg8u6UrNdFy1Qynh6wac_lxnyuD7TSBsd2m22fa5YCW5MxC5MCOaPDvJJZkNaroOLQgkHRAjf6j-Ay_RisO5239sgZ94xdrnYtS2imSxg1Hiy6dO-60Jfl-lY8F8xLNRlnIZ3urzyYUsTEGL5I_yg&gsessionid=icvZ06V-T9bgZQTlyX6FbIx6j3fDUfcqrxkMI2K-EICfWJdQdBFhzw)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  The WisdomTree Emerging Markets High Dividend ETF (DEM) was launched on 07/13/2007, and is a smart beta exchange traded fund designed to offer broad...
- [Did distributions from Korea's largest ETF by assets weigh on KOSPI?](https://www.google.com/goto?url=CAESdwHEIkXXEL-4mrbtZlZS7dQFz8uSFWUGssVXYgDwX-P-n9fyk7nzuEEKlJ_SdQdheJN0HvcK4Y6QtDCQHlqEfsaLfO1GqcOkYQoAdsMoEmWhb7HqsdepLBg0ewddl_KQs7e3nr8INbhMLlpEh3UcWPktC3ylsklU&gsessionid=icvZ06V-T9bgZQTlyX6FbIx6j3fDUfcqrxkMI2K-EICfWJdQdBFhzw)  
  <sub>머니투데이, 8 hours ago</sub>  
  Illustration by Im Jong-cheol EWY, the largest U.S.-listed exchange-traded fund (ETF) tracking the South Korean stock market, which had been drawing foreign...
- [EWY ETF Ex-Dividend Triggers Sharp Decline in Chain Positions and Soaring Short Funding Rates](https://www.google.com/goto?url=CAESswEBxCJF14r5fPJpMc-EylBgXVIa3WONWZCeVmxGOuJQ5dKtQQ1eZvlgrGkK85eZd5uPJpa_rH_d0yeHhI5_QmJcR5opjsRbSvpxB3E382WSskROt66iiEFW3jKfA6mwpEVOraoxFhN13tdGtXOaq0ygE1MyzmC-0LD11Byt6jph1oxsLmq4zCkoSDR8Z4AQ94bw8LC6TAcWy6SQ3G84DyfggVbJDYPG7_9xytABKotf_qy7_A&gsessionid=icvZ06V-T9bgZQTlyX6FbIx6j3fDUfcqrxkMI2K-EICfWJdQdBFhzw)  
  <sub>KuCoin, 11 hours ago</sub>  
  ME News reports that on December 15 (UTC+8), according to TradingBeats monitoring, as the iShares MSCI Korea ETF (EWY), which tracks the South Korean stock...
- [Asia stocks slip as China macro data disappoints; markets eye G20 summit and major rate decisions](https://www.google.com/goto?url=CAESwgEBxCJF1_ZdyyMJ_kYIVJBEDdGwaiZToEFDc54S9UiEG24slv9khgyZaDHLc6LlQ00sKUP52D9EvtiR_lDLcyeOPnn5naJ2P2_2dG80MM-5S3ISbVACjb9SACd8-i1M0YvubrRn8InPmXFrKkALozXUwEC4kEtZO6QcaNqnWksGPs9d6ytj7mOE0y9qeaSt-goozmXYUgkKR2RvBIp9BzQyehlOSGtrlLVsePGYAcw0mlE1j1hAnSgjf7lLUXb4tjiZWg&gsessionid=icvZ06V-T9bgZQTlyX6FbIx6j3fDUfcqrxkMI2K-EICfWJdQdBFhzw)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Asian equity markets retreated on Tuesday as weaker-than-expected Chinese economic data, caution around the G20 Summit, and expectations for global interest...
- [US stock futures up as Oracle results boost AI sentiment](https://www.google.com/goto?url=CAESiwEBxCJF13bRdPr6A0Ae5pkovoCiCOFcSqCDyEuXfo4oVil6eTGNv_bR_AvtS0StDDuJKUh-kXgTse8Yts9kcyoR-dpnlnEfne-TSNjgxqo48ggl_oGC52PDZCCcHCmz1G6TacPjFoAn5Vw5OdU4egSGNxWcVCTopoBSiMfrQXKN0v8D6aQZRukgWkbS&gsessionid=icvZ06V-T9bgZQTlyX6FbIx6j3fDUfcqrxkMI2K-EICfWJdQdBFhzw)  
  <sub>Yahoo! Finance Canada, 2 hours ago</sub>  
  By Purvi Agarwal and Anjana Jayakrishnan Nair Dec 15 (Reuters) - US stock index futures rose on Tuesday after Oracle's upbeat revenue forecast eased...
- [CIBC Global Asset Management introduces CIBC Build Canada Fund, aligning clients with Canada's nation-building priorities](https://www.google.com/goto?url=CAESkwEBxCJF1wni2xlENc0c2VQoTTt0rSAxBaxNDseYkd64O7QN8fhFU49Ui6YtDOe2ljQSS1pY2JLjWqShpglOQ_5LBZthY-sYIfBqEdnuwNMBg12PyvgHmA7qhMzjHDwd5CUHTBp-FB_OzIGJI-l3-WFv51n4Q0_ysJKYQcqVvvEepDicGNW2kZjab3kTQyQyMihRtB8&gsessionid=icvZ06V-T9bgZQTlyX6FbIx6j3fDUfcqrxkMI2K-EICfWJdQdBFhzw)  
  <sub>Yahoo! Finance Canada, 3 hours ago</sub>  
  CIBC (TSX: CM) (NYSE: CM) – CIBC Global Asset Management™ (CIBC GAM) today launched the CIBC Build Canada Fund ("the Fund"), a Canadian equity solution that...
- [The S&P 500 is having its fourth-worst start to December since 1950, but history says a Santa Claus rally could still be coming](https://www.google.com/goto?url=CAES6gEBxCJF10s9NPvyMsHg_dCWrgt7Ppr5gBMdD9wqJb_V_YH492K1H4Af-M48_PZOAXKNk_jg30mAfEnArt799vAUcaOOr9iYqF5Ak_RRR4AI6bTad6yEf6cqLz6ESgW3ImdlYEKJwOUZKz40eoHqRdOiXmYcip85AFPFHoakQZ5TsCTK74eLjbBjBHeuVxmP-bWA6zdgX8W0NI-CIH_zakeO8o0bW9wmiFVZBR3tOwpHEUpcRDtaCNZMo9oHpepQcKjd5QBrOCCwcPux0kvpgYXpvplw2MqxQxxaxitTWGSpkQjpOvVfdlSs6xE&gsessionid=icvZ06V-T9bgZQTlyX6FbIx6j3fDUfcqrxkMI2K-EICfWJdQdBFhzw)  
  <sub>Yahoo! Finance Canada, 2 hours ago</sub>  
  Don't bury the Santa Claus rally under a mountain of coal just yet. The S&P 500 (^GSPC) is down 4.9% through the 10th trading day of December as investors...
- [Greene Concepts Issues Formal Retraction of October 22, 2026 Mission Springs Press Release](https://www.google.com/goto?url=CAESlAEBxCJF1wO4yaf3BqD7HQpjXZitPPKTrChER2k2qNab_a_Si1fFZch0swdDQr6rmPEOqWy_kELwAPjRv0liVWODv3jXsM3rTPBOf_KjsIAkEVQH8ChLNaz9e_-augTpTBjDQjXJJ_24p-o4ilfQRlOKBrwsTXesmSnz-dJ8Ev0uDDS7R85WLvwV4INwsX-p5z-4yXDm&gsessionid=icvZ06V-T9bgZQTlyX6FbIx6j3fDUfcqrxkMI2K-EICfWJdQdBFhzw)  
  <sub>Yahoo! Finance Canada, 2 hours ago</sub>  
  MARION, NC / ACCESS Newswire / December 15, 2026 / Greene Concepts, Inc. (OTCID:INKW) hereby retracts in its entirety its October 22, 2026 press release...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 120.23 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 139.66 (-13.9%), 50d 149.20 (-19.4%), 200d 164.66 (-27.0%); 50d below 200d
Momentum: RSI(14) 34.7 | MACD -2.953 vs signal -2.174 (histogram -0.778)
Returns: 1d -13.8% | 5d -17.9% | 1m -15.8% | 3m -31.5%
52-week range: 88.58 - 219.20 (now 24.2% of the way up)
Volatility: ATR(14) 7.48 (6.2% of price) | annualised 20d 85.4%
Volume: 0.36x the 20-day average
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
Three-year record: +34.6% a year | beta to the market 2.70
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 75.60M | fund size: 9.09B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.11 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 30.69 (-5.1%), 50d 34.58 (-15.8%), 200d 36.21 (-19.6%); 50d below 200d
Momentum: RSI(14) 34.7 | MACD -0.978 vs signal -1.005 (histogram 0.027)
Returns: 1d -2.4% | 5d -5.1% | 1m -9.7% | 3m -22.3%
52-week range: 28.54 - 43.54 (now 3.8% of the way up)
Volatility: ATR(14) 0.96 (3.3% of price) | annualised 20d 47.3%
Volume: 0.09x the 20-day average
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
Three-year record: +2.2% a year | beta to the market 0.76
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
Weighted price target: +37.0% above the current prices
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
Shares outstanding: 200.55M | fund size: 5.84B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.54 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 60.21 (-1.1%), 50d 62.81 (-5.2%), 200d 66.37 (-10.3%); 50d below 200d
Momentum: RSI(14) 43.0 | MACD -0.833 vs signal -0.851 (histogram 0.019)
Returns: 1d +1.0% | 5d -3.6% | 1m -7.8% | 3m -11.9%
52-week range: 56.26 - 81.60 (now 13.0% of the way up)
Volatility: ATR(14) 1.50 (2.5% of price) | annualised 20d 40.9%
Volume: 0.10x the 20-day average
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
Three-year record: +22.1% a year | beta to the market 1.15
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
Weighted price target: +31.2% above the current prices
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
Shares outstanding: 7.90M | fund size: 470.41M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wrapped VanEck Gold Miners Tokenized ETF (xStock): Funding, Investors, Team and Key Events](https://cryptorank.io/price/wrapped-vaneck-gold-miners-tokenized-etf-xstock)  
  <sub>CryptoRank, 6 hours ago</sub>  
  Wrapped VanEck Gold Miners Tokenized ETF (xStock) project overview: total raised, funding rounds, investors, team, airdrop activity and key events.
- [Gold price extends retreat on strong dollar, outlook for more Fed rate hikes (GLD:NYSEARCA)](https://seekingalpha.com/news/4682381-gold-price-extends-retreat-on-strong-dollar-outlook-for-more-fed-rate-hikes?source=feed_tag_gold_and_precious_metals)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Gold and silver futures fell for the third straight session since the US Federal Reserve raised rates and signaled further increases next year.
- [Global X Gold Explorers ETF (GOEX) Stock Price | Quotes & News](https://www.google.com/goto?url=CAES_AEBxCJF16D-fGekI730i6Nr7g2H91tt6B6t97jObcymn5XF_kbLUXfPJtIkpU-9lYNtBQ-2BSv-5r_vgI7xaHfHUAeaY5h1cgumfbzoVFEztclylIQ9TFBCg7gHSqPykyCYKLC5pGswHrVKJsRCCYuz2df0C5qZU2mNz0c1XL4EwVGHbvG_gvOvtoQLol8UJds0DXeLNcyHF_gPX6tpIM3L1E2pSsiRRvafY2sTD-1zL3ASLgvG-ojOeT_UCZEG1t5K5y7PifcpcTnIeBXcCh4gpHCQJh2upI1HfQAkfx2YDrXKFwFotbXfCKtvFCqh-ZYxshkzR6V22Aptj5o&gsessionid=H8aHL2PwOTa9MclDXPb0h6BdT9Pmwg1YHDilRnKI7m59Gglv-DUpfA)  
  <sub>Moomoo, 23 hours ago</sub>  
  Track the latest Global X Gold Explorers ETF (GOEX) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [Gold Price Forecast — XAU/USD ($3,691) $3,880 Upside Target on PBOC's 25th Month and 105.76 Dollar Peak](https://www.google.com/goto?url=CAEStgEBxCJF17FCySqrO_0nHqcSoIxSXAfociuUylbq64ShuF6Pi4SRCT0SvLZpfZXzy2LQ5R1FX6GsBjIp8RgDur16QDeUO3awdWbB7jjxh99ACa9XkTHicrtqu47WTT051nt8LGi2Q3V5vHG4JjSXjj2oA2PtuT1S4RB56LPiiUACcryyQr4cmE5F-SQ3JVr8pybNuLp9q9S3J8UaqNzILO_rQmKEYLVBWkI7FfdbkaQfdoDCcBlSpA&gsessionid=H8aHL2PwOTa9MclDXPb0h6BdT9Pmwg1YHDilRnKI7m59Gglv-DUpfA)  
  <sub>TradingNEWS, 21 hours ago</sub>  
  Trading News Gold slipped $38.70 to $3691 as the dollar index held 105.54 near a 21-month high, but 19.9 tonnes of PBOC buying keeps the $3640 floor inta...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 77.57 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 77.52 (+0.1%), 50d 81.64 (-5.0%), 200d 86.83 (-10.7%); 50d below 200d
Momentum: RSI(14) 46.3 | MACD -0.696 vs signal -0.836 (histogram 0.140)
Returns: 1d +2.2% | 5d -4.8% | 1m -5.0% | 3m -16.4%
52-week range: 68.40 - 115.84 (now 19.3% of the way up)
Volatility: ATR(14) 3.30 (4.3% of price) | annualised 20d 60.7%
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
Three-year record: +40.3% a year | beta to the market 0.94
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
Weighted price target: +24.9% above the current prices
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
Share count change: 1 week: +5.2% (1.20B) over 7d | 1 month: +7.3% (1.64B) over 31d
Shares outstanding: 311.91M | fund size: 24.20B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/IGV/)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  iShares Expanded Tech-Software Sector ETF (IGV) · -2.79% · -5.13% · 5.84% · -10.27% · -11.09% · 18.49% · 845.81%. Key Events.
- [Which Funds With Software Exposure Best Capture AI Cyberattack Demand?](https://finance.yahoo.com/markets/stocks/articles/funds-software-exposure-best-capture-130810497.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  You might expect software themed funds to move together, yet one of these ETFs has roughly 93% in software while another has only about 27%,...
- [Can U.S. software stocks shake off AI volatility for a steadier 2027?](https://www.google.com/goto?url=CAESvQEBxCJF16w444eozRj2NagsB6kHZyN8VjzYTD6rGgYQHpQMosApXNTGI2RE4G01kJUKiHv_JtsNpT7ZxW2T_BoF1YqNcGA25xuo53rJH5K9mfLXrzpjZUH_LQCDxJGfdwP9ZyWbDIhU7iSwWUvr0Vs-jEDp5Dj9pRKuOeI5MLthwuwopXrHWnmLzoXyUtdqUiKD-mKuu6-7gO7gfIVHDkI_n6D99DqvJri-HyjR_zxe_oOwuvvUIHi8f2Mr5dM&gsessionid=uAiDxLxM2UNl27jWNA3_HCUp0UGWXEo-FRB5rPd6mCy0RwudgAm3-g)  
  <sub>Investing.com, 2 hours ago</sub>  
  Investing.com -- The data points to more volatility, not less, heading into 2027. Software has moved from "growth darling" to "AI-disruption debate",...
- [What's Going On With Palantir Tech Stock on Tuesday?](https://www.google.com/goto?url=CAESowEBxCJF1yZEQrSprtsDl-Anrc1pH27KfrjS4G6hSq4bO4TGjQb0ohy09txPiziHEueuKeEx09C_IEn5hS3LgyPJavZt6CA4tzCbLy3JLQKCe8lnXyf7w-Pp29bpW2JUkhCRw0qqH5lV6hQyj6SCzikI4kY2fa3jbUJjUrClSPjqMpcU-AW4ixvIWPX7YXgonz21cj4IKSb7zs4BLiuIOfKxIRsh&gsessionid=uAiDxLxM2UNl27jWNA3_HCUp0UGWXEo-FRB5rPd6mCy0RwudgAm3-g)  
  <sub>Benzinga, 3 hours ago</sub>  
  Palantir stock (PLTR) rises in premarket trading as 148% U.S. commercial revenue growth, sovereign AI adoption, and strong hospital results boost investor...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 96.22 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 97.77 (-1.6%), 50d 102.85 (-6.4%), 200d 95.76 (+0.5%); 50d above 200d
Momentum: RSI(14) 42.4 | MACD -1.103 vs signal -1.094 (histogram -0.009)
Returns: 1d +0.2% | 5d -6.3% | 1m -4.9% | 3m -8.3%
52-week range: 74.67 - 112.67 (now 56.7% of the way up)
Volatility: ATR(14) 3.09 (3.2% of price) | annualised 20d 36.5%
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
Three-year record: +6.9% a year | beta to the market 1.15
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
Weighted price target: +32.2% above the current prices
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
Shares outstanding: 12.50M | fund size: 1.20B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.37 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 52.76 (+1.2%), 50d 50.09 (+6.5%), 200d 49.09 (+8.7%); 50d above 200d
Momentum: RSI(14) 63.3 | MACD 0.794 vs signal 0.911 (histogram -0.117)
Returns: 1d +0.1% | 5d +0.3% | 1m +3.7% | 3m +12.4%
52-week range: 45.42 - 54.56 (now 86.9% of the way up)
Volatility: ATR(14) 0.54 (1.0% of price) | annualised 20d 15.1%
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
Three-year record: +4.1% a year | beta to the market 0.45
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
Weighted price target: +13.8% above the current prices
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
Share count change: 1 week: +0.5% (39.62M) over 7d | 1 month: +28.2% (1.71B) over 31d
Shares outstanding: 145.44M | fund size: 7.76B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Aerospace & Defense ETF (ITA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ITA/)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  iShares U.S. Aerospace & Defense ETF (ITA) · 1.13% · 1.73% · -6.65% · 0.88% · 4.22% · 118.53% · 742.99%. Key Events. Baseline. Advanced Chart. Loading...
- [Which Aerospace & Defense ETFs Best Capture The $766B Arms Boom?](https://simplywall.st/etfs/us/bats-ita/news/which-aerospace-defense-etfs-best-capture-the-766b-arms-boom)  
  <sub>Simply Wall St, 3 hours ago</sub>  
  You are probably asking a simple question. If three aerospace and defense ETFs all claim the same theme, how different can ITA, PPA and XAR really be for...
- [Aerospace And Defense ETFs After The $766B Arms Revenue Record](https://www.google.com/goto?url=CAESnQEBxCJF1-lIjl6RMZdM3lW5m4PBS3Iv0GT46T5DJonKCo7Q3rTqc36CQhY0OaERNVsMyH0yXguXPJ8yeDHDsuoWTp4Zn6hdt1Dx9tq6iVXCGRieDYM7B5oLn0ln7zMlG5ldnpcexzymi7mvhuyhq9aGcdA0bg1zH3W50t7CthodwZLvlaTra1FrA_QfZniZdu4IXKyHiejJgHaLdlDR&gsessionid=mUOt72x_ZyboYt5VrNCpk-kTyVOpJphZYpDtKdMCa9IfQ47q2nI7xA)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Aerospace and defense ETFs can look almost identical from their tickers, yet the mix of companies inside can pull your money in very different directions.
- [Italy vs Kuwait | Prediction Markets](https://www.google.com/goto?url=CAESuAEBxCJF16doNnFu68ZWXppTa-Q9-zXwWZNC8bPhEitZL5tirfuUihZMeQtI3xabzSeEddf6psjCEoFrLpKTPbuhPHuYMQwg-9nf8hYLD1kc2kJuCJOPT2qowXnwIe8_LWMT71JZ--_at-4Ygso8twy8L40vEtM8Ay58-JWnyCw8jew9Yk6138xne_OeK33dH1dHzw4jkYe1eaHHtNN1ptPQtG8CttZCwCGSqINszKnl_3xusfKcoczb&gsessionid=mUOt72x_ZyboYt5VrNCpk-kTyVOpJphZYpDtKdMCa9IfQ47q2nI7xA)  
  <sub>Coinbase, 14 hours ago</sub>  
  Live odds for “Italy vs Kuwait”: Italy leads at 0%. Trade on the future with Coinbase Predictions.
- [Turkey to offload Russian S-400 system in bid for F-35 jets](https://www.google.com/goto?url=CAESnQEBxCJF18WCqKbST31uAWvL4M4zB7sKtntdnKcDT-Yb8L6VF0yoCsNYK26V9PwuXuhY-PjtneehzcwlLaM35dvW9mGfYG7x52mVgK6S0FPcVDCaSGZjmcZCQIUZtyUuYKxWT8RvnZKxXU0IAodcV9OUaQPGN8KSI8v2aCcnsv8HQceSKooRHpHUEFCWWR8SbF2X7DtnLCiu3jr36I5R&gsessionid=mUOt72x_ZyboYt5VrNCpk-kTyVOpJphZYpDtKdMCa9IfQ47q2nI7xA)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  Trump says Turkey agreed to offload Russian S-400s for a substantial number of F-35s; Ankara still seeks six jets from its original contract.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 72.48 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 71.07 (+2.0%), 50d 70.24 (+3.2%), 200d 75.07 (-3.5%); 50d below 200d
Momentum: RSI(14) 53.9 | MACD 0.781 vs signal 0.646 (histogram 0.135)
Returns: 1d -0.4% | 5d -0.0% | 1m +1.4% | 3m +1.0%
52-week range: 66.17 - 84.41 (now 34.6% of the way up)
Volatility: ATR(14) 1.53 (2.1% of price) | annualised 20d 26.0%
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
Three-year record: +22.1% a year | beta to the market 0.99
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
Weighted price target: +17.0% above the current prices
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
Share count change: 1 week: +1.1% (125.14M) over 7d | 1 month: -5.3% (-649.48M) over 31d
Shares outstanding: 161.52M | fund size: 11.71B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The freight recovery is picking up steam (IYT)](https://seekingalpha.com/news/4682272-the-freight-recovery-is-picking-up-steam)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  The November Cass Freight Index shows shipments up 6.9% year over year, expenditures up 31.4% and truckload linehaul rates up 11.8%.
- [iShares U.S. Home Construction ETF (ITB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ITB/)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  Find the latest iShares U.S. Home Construction ETF (ITB) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 78.43 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 81.41 (-3.7%), 50d 81.45 (-3.7%), 200d 82.08 (-4.5%); 50d below 200d
Momentum: RSI(14) 38.8 | MACD -0.715 vs signal -0.197 (histogram -0.518)
Returns: 1d -0.2% | 5d -3.2% | 1m -6.3% | 3m -2.2%
52-week range: 72.18 - 90.01 (now 35.1% of the way up)
Volatility: ATR(14) 1.67 (2.1% of price) | annualised 20d 25.3%
Volume: 0.16x the 20-day average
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
Three-year record: +8.8% a year | beta to the market 1.13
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
Weighted price target: +27.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 2.80M | fund size: 219.60M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Beacon Financial's Low Valuation Is Not Enough To Justify An Upgrade (NYSE:BBT)](https://seekingalpha.com/article/4977865-beacon-financials-low-valuation-is-not-enough-to-justify-an-upgrade?source=feed_all_articles)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  Beacon Financial's (BBT) Q3 margin rose to 3.85%, while nonperforming loans climbed to 0.91% from 0.63%; shares trade at 1.14x tangible book.
- [The Dollar Just Hit a 21-Month High — And 40% of S&P 500 Revenue Is Overseas. Here Are the Stocks at Risk](https://www.benzinga.com/markets/forex/26/12/64142722/dollar-21-month-high-stocks-at-risk)  
  <sub>Benzinga, 18 hours ago</sub>  
  A surging dollar threatens overseas revenue for major S&P 500 companies, while utilities, regional banks and homebuilders face less direct currency...
- [Morning Brief: Oracle's Q2 Earnings Beat Estimates; China Signals Bigger Fiscal Stimulus in 2027 as Domestic Activity Loses Momentum; Focus on G20 - Christophe Barraud](https://www.google.com/goto?url=CAESUgHEIkXX72S9UB6G43zASZuArnqwMBR8jPQ9lCRdhqofkMmbaoD1jf0dyAY-c3TCKWZqUtqEr-BDgmioGtNJ5KUaXwSoOV9wcgUZ2i69pk17fig&gsessionid=JcUS3oou3c2ICGbqSenN0CS7sYTKY7Y7apEK-JCFfKj8HS75QWDzDA)  
  <sub>Howl.Link, 6 hours ago</sub>  
  Find here our morning brief which compiled the main macro news -- released on Twitter -- concerning Americas, Asia and Europe.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.50 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 67.24 (-8.5%), 50d 69.78 (-11.9%), 200d 70.87 (-13.2%); 50d below 200d
Momentum: RSI(14) 17.8 | MACD -2.362 vs signal -1.682 (histogram -0.680)
Returns: 1d -0.1% | 5d -6.3% | 1m -15.5% | 3m -15.5%
52-week range: 61.50 - 77.93 (now 0.0% of the way up)
Volatility: ATR(14) 1.40 (2.3% of price) | annualised 20d 16.7%
Volume: 0.12x the 20-day average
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
Three-year record: +11.5% a year | beta to the market 0.90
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
Weighted price target: +36.8% above the current prices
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
Share count change: 1 week: +6.8% (249.93M) over 7d | 1 month: +16.1% (545.65M) over 31d
Shares outstanding: 64.12M | fund size: 3.94B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Saudi Arabia is said to advance $24B F-35 purchase from Lockheed Martin (LMT)](https://seekingalpha.com/news/4682258-saudi-arabia-is-said-to-advance-24b-fminus-35-purchase-from-lockheed-martin)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Saudi Arabia and the United States have reached an agreement on the proposed purchase of as many as 48 F-35 fighter jets, paving the way for contract...
- [CSOP Brings Hong Kong-Listed Emerging AI Leaders to Malaysia with Secondary Listing of CSOP Hang Seng Pioneer Technology Index ETF](https://newswav.com/article/csop-brings-hong-kong-listed-emerging-ai-leaders-to-malaysia-with-secondary-A2612_1wD6N8)  
  <sub>Newswav, 9 hours ago</sub>  
  KUALA LUMPUR, MALAYSIA – Media OutReach Newswire – 7 December 2026 – CSOP Hang Seng Pioneer Technology Index ETF (HKEX: 3149.HK; Bursa Malaysia: 0843EA)...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.81 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 35.23 (-4.0%), 50d 35.20 (-3.9%), 200d 37.41 (-9.6%); 50d below 200d
Momentum: RSI(14) 27.7 | MACD -0.172 vs signal -0.041 (histogram -0.132)
Returns: 1d -2.5% | 5d -4.8% | 1m -6.1% | 3m -9.2%
52-week range: 33.69 - 40.63 (now 1.7% of the way up)
Volatility: ATR(14) 0.35 (1.0% of price) | annualised 20d 13.2%
Volume: 0.18x the 20-day average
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
Three-year record: -1.8% a year | beta to the market 0.11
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
Share count change: 1 week: +1.0% (5.42M) over 7d | 1 month: +2.3% (12.15M) over 31d
Shares outstanding: 15.80M | fund size: 534.20M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Asia stocks slip as China macro data disappoints; markets eye G20 summit and major rate decisions](https://seekingalpha.com/news/4682405-asia-stocks-slip-as-china-macro-data-disappoints-markets-eye-g20-summit-and-major-rate-decisions)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Asian equity markets retreated on Tuesday as weaker-than-expected Chinese economic data, caution around the G20 Summit, and expectations for global interest...
- [iShares MSCI China ETF Sets $0.6161 Semiannual Distribution](https://www.tokenpost.com/news/investing/75666)  
  <sub>www.tokenpost.com, 8 minutes ago</sub>  
  The iShares MSCI China ETF (MCHI) declared a semiannual distribution of $0.6161 per share, with payment scheduled for Dec. 18. The fund set Dec.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.21 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 47.13 (-2.0%), 50d 49.21 (-6.1%), 200d 53.69 (-13.9%); 50d below 200d
Momentum: RSI(14) 37.3 | MACD -0.744 vs signal -0.801 (histogram 0.057)
Returns: 1d -1.3% | 5d -2.2% | 1m -6.8% | 3m -11.7%
52-week range: 46.02 - 64.26 (now 1.0% of the way up)
Volatility: ATR(14) 0.71 (1.5% of price) | annualised 20d 22.3%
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
Three-year record: +7.9% a year | beta to the market 0.51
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
Weighted price target: +65.7% above the current prices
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
Share count change: 1 week: +0.3% (14.33M) over 7d | 1 month: +5.7% (289.20M) over 31d
Shares outstanding: 116.36M | fund size: 5.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Stranded GPUs, Unfunded Buildouts: Oracle Shows AI's Scariest Risks Fading (NASDAQ:SMH)](https://seekingalpha.com/article/4977950-stranded-gpus-unfunded-buildouts-oracle-shows-ais-scariest-risks-fading)  
  <sub>Seeking Alpha, 21 minutes ago</sub>  
  Oracle (ORCL) Q2 FY2027 results ease AI demand and funding concerns, supporting selective accumulation of chipmakers and the VanEck Semiconductor ETF (SMH).
- [Options Whale Alert: $675K Bearish Long Put Opened on $SMH](https://www.moomoo.com/news/post/1007559503/options-whale-alert-675k-bearish-long-put-opened-on-smh)  
  <sub>Moomoo, 16 hours ago</sub>  
  VanEckSemiconductor ETF(SMH.US)$ closed down 2.85% at $414.88. A trader bought 45000 Dec 21, 2026 $305.00 puts to open a Long Put.
- [SMH.PA interactive stock chart | VanEck Semiconductor UCITS ETF stock](https://www.google.com/goto?url=CAESZQHEIkXXn9Xl7pLDKz6bipCXXwe4cwh3G5yoGQvpf3s9jQ3Y-vfhJ0_y5JfmdFg6Vj7Fx4TzCpMA9IrApaodvdJEG6wQuQ9euSEe8C6mPPKi6ABxd2Nc5n_l7kx2opVmOeYyUHLW&gsessionid=DbkbZBUPVe5PUP5TBVvAnFIVfDlloE6ovlgyQQot6Uss2SmlcU67tQ)  
  <sub>Yahoo Finance Australia, 5 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [2027 Tech Sector Outlook: This Is The Time To Buy AI (NASDAQ:SMH)](https://www.google.com/goto?url=CAESmAEBxCJF18F14yqFvc4y-Txs6HxJ2EUSO0ToaxuihJKC2VAkXCo1YAhmhGma3lYEk5GGvcVlhjj0CZLVazGmGgQIwoTgzFvdOX5hCl589XHv_T203UxSqLqjhNjmWbvf3L1K0UD3WP7e5GBjWxPiR8fCWEbSJY7bL2Sq-WEqliFQuKn68CC34egL-gdKInPxld9MCdRGP4kmig&gsessionid=DbkbZBUPVe5PUP5TBVvAnFIVfDlloE6ovlgyQQot6Uss2SmlcU67tQ)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  The bull case for Alphabet and Nvidia: Alphabet trades below 20x earnings with consensus growth above 20%, while Nvidia trades at 8x forward earnings.
- [Semis selloff still has 3-6 months left – Oppenheimer (SOX)](https://www.google.com/goto?url=CAESmgEBxCJF1-io5BPgaeMJvom3QGMBTg8NOULxU4CGeJ-14rBIJDG14KzJYgjFWuZanY0w16OES-ugo3Vd3vqUOT_nr5sajB2R8dnCeB9OebFHkGlGXQJND3d4YouQkUVcKN0HNwKmUC8nYP4RcrjldBLukDdY2SQb0tDUCTzSzTfG08M-7kGagGZebS3i06p4L-msQiDEZPV-XJIU&gsessionid=DbkbZBUPVe5PUP5TBVvAnFIVfDlloE6ovlgyQQot6Uss2SmlcU67tQ)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Oppenheimer analysts say the semiconductor sector (SMH) still needs three to six months to establish a base before any sustained upside can materialize.
- [I'm Buying 3 AI Stocks That The OpenAI Scare Left On Sale (NASDAQ:QQQ)](https://www.google.com/goto?url=CAESmQEBxCJF118KD-I8RrwS-IsnwnC_dB8S7BIJ0HetmgljlxdROsjO6zHznSVml817rjF334Nfvx1lE_tm0zozN5zEA_CAGqXIW-bW6SQkpQeJwv5xtLtkMjhA7Xp1b-F9KxvG6IpuN_c9EB276qk5ZUEXV329Gb4hv-p_UTFme5wafqN9pcWangSXEeVcLHdtPRnlRmVshtNuow0&gsessionid=DbkbZBUPVe5PUP5TBVvAnFIVfDlloE6ovlgyQQot6Uss2SmlcU67tQ)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The bull case for Broadcom, Celestica, and Coherent: AI infrastructure bottlenecks, with Broadcom reporting 245% quarterly AI revenue growth.
- [Stock Market Reverses Bearishly Lower; Could This Industry Group Pull Indexes To New Lows?](https://www.google.com/goto?url=CAESzgEBxCJF1-azu9NH6cyjgoLTbgaCiVtuxry2QQGAw56q6eF5MAhQ6--wQ5fJe-uEU7zohjVxs1Mc3Bg3g-EmLYMF6NcsZBFOv08tVTcO2b3czWSft4c6W2Do0QmMf-mAkR55nbK8VF_GIB6cHKtd2iY7dTfX-hmcfAxJfiWil3G4ovFyDiucRnuVcSYINyzyG2nYztDhqSsgooFs1vQumIA2hOJu8ERIz5WJ0_mN2BvdF-h3xLGV9-kyP4666KJo1rAhEYgKpTmTKy4ERhz8LA&gsessionid=DbkbZBUPVe5PUP5TBVvAnFIVfDlloE6ovlgyQQot6Uss2SmlcU67tQ)  
  <sub>Investor's Business Daily, 15 hours ago</sub>  
  The stock market forfeited decent early gains and fell broadly. The semiconductor industry group is showing pronounced bearish action.
- [The Semiconductor Unwind Is Still Holding the Stock Market Hostage](https://www.google.com/goto?url=CAESqgEBxCJF17KCMLPl_P-7-FFnh80JUBd6NMl5Js58QbUXSKppLPetkNwwtk_pB_Oq01RgqZWPoqrAJOZ3dazDY4_DKerEDGA5FK11Q2bSj4BM6ifnhx80zh1fDE0CaN4MpSTNdrPDCs9yb2RBNZDV5HD7oD0uSnMbAZcErA2o9T74y8ZEJrF7SXNxba0eInlmO4zL4KkXH2F0D5brydseQOiWC_ptO_U0KD1C9Q&gsessionid=DbkbZBUPVe5PUP5TBVvAnFIVfDlloE6ovlgyQQot6Uss2SmlcU67tQ)  
  <sub>Investing.com Canada, 2 hours ago</sub>  
  Market Analysis by Michael Kramer covering: S&P 500, CBOE Volatility Index, CBOE Vix Volatility, VanEck Semiconductor ETF. Read Michael Kramer's Market...
- [AI dominates fund managers' top tail risks - BofA (AIQ:NASDAQ)](https://www.google.com/goto?url=CAESkAEBxCJF16LKQQ1V_6es8Vp6sHy6OumlgHWFpTOak90JfpeNcCpC6R5v1dnYjIbjXnKdNZ8PZhPXpggrSqAdXSPz8Zg5N6Kt440SjoxJGdiND9bI7TFmGqtnIGlbZycPp_LAdbD4PDk_qluTF6e6ROO701RydlPiROZlVHlEwCDdyTUdFw6GsMuf8jmbKpn11mI&gsessionid=DbkbZBUPVe5PUP5TBVvAnFIVfDlloE6ovlgyQQot6Uss2SmlcU67tQ)  
  <sub>Seeking Alpha, 6 minutes ago</sub>  
  BofA's December survey finds 35% of fund managers see an AI bubble as markets' top tail risk, narrowly ahead of hyperscaler credit at 34%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 418.02 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 437.69 (-4.5%), 50d 497.78 (-16.0%), 200d 527.25 (-20.7%); 50d below 200d
Momentum: RSI(14) 41.2 | MACD -20.836 vs signal -21.722 (histogram 0.886)
Returns: 1d +0.8% | 5d -1.2% | 1m -14.1% | 3m -23.4%
52-week range: 339.24 - 668.91 (now 23.9% of the way up)
Volatility: ATR(14) 23.12 (5.5% of price) | annualised 20d 85.9%
Volume: 0.08x the 20-day average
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
Three-year record: +37.5% a year | beta to the market 2.32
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
Weighted price target: +68.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 11.67M | fund size: 4.88B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.53 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 29.47 (-6.6%), 50d 31.00 (-11.2%), 200d 37.37 (-26.3%); 50d below 200d
Momentum: RSI(14) 30.5 | MACD -0.832 vs signal -0.800 (histogram -0.032)
Returns: 1d -5.0% | 5d -3.7% | 1m -14.5% | 3m -23.9%
52-week range: 27.53 - 43.74 (now 0.0% of the way up)
Volatility: ATR(14) 0.61 (2.2% of price) | annualised 20d 28.5%
Volume: 0.29x the 20-day average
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
Three-year record: -3.3% a year | beta to the market 0.59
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
Weighted price target: +38.3% above the current prices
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
Shares outstanding: 15.65M | fund size: 430.84M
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.81 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 95.14 (+0.7%), 50d 94.06 (+1.9%), 200d 95.07 (+0.8%); 50d below 200d
Momentum: RSI(14) 53.6 | MACD 0.238 vs signal 0.348 (histogram -0.110)
Returns: 1d +1.0% | 5d -0.1% | 1m -0.7% | 3m +2.5%
52-week range: 87.00 - 100.95 (now 63.2% of the way up)
Volatility: ATR(14) 1.34 (1.4% of price) | annualised 20d 15.5%
Volume: 0.07x the 20-day average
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
Three-year record: +8.4% a year | beta to the market 0.78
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 370.18M | fund size: 35.47B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Biotech ETF (XBI) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XBI/)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  State Street SPDR S&P Biotech ETF (XBI) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET,...
- [ETF Inflows Top $2 Trillion for the First Time](https://www.etf.com/sections/weekly-etf-flows/etf-inflows-top-2-trillion-first-time)  
  <sub>ETF.com, 20 hours ago</sub>  
  Investors added $67.3 billion to ETFs last week, pushing 2026 inflows past $2 trillion for the first time ever with three weeks left in the year.
- [KURA, IMMX And BCRX Stocks Slide Ahead Of New Trial Catalysts — Retail Turns ‘Extremely Bullish’ On Two Of Monday’s Biggest Losers](https://www.google.com/goto?url=CAES9wEBxCJF10ntNhdVZhrY3MXJCwSrn-kGCZ8mPqoWmdkNHks-T0sDliwrdA_yXyw0cEhuc-S14ddN98yxTA6soPOof7bVzqvWnUib689y88wKQMmXdRTxtbhsuUKLfaIZy0mAHp-bTFb6x0eQoF268MpeSAi_qXohTrXnrT-F7jXbC9R6-AFZQFfbO43IL71sNI0KV8FLAyX36hYQ0VOeyQlzjktm2DycSelX-FnAMU6cjirICFxwPJg5x5j4BT8G6DuOIj2b_2JSGgzIWw9WQp0bkw192c0JAOKyMSX84Lh_d0bSY_Au2JZUQOdNxF4bXiVfADIP3033&gsessionid=GLX_cEJQ4UoP6_9rTINZTbDwIvLw-l0xr3FHWjgZx_K2pYdOKO8l4A)  
  <sub>TradingView, 7 hours ago</sub>  
  Kura Oncology (KURA), Immix Biopharma (IMMX) and BioCryst Pharmaceuticals (BCRX) all closed lower on Monday, but retail sentiment turned 'extremely bullish'...
- [Sector Review: Surveying The Damage From AI And Technology Stocks After A Volatile Week - TalkMarkets](https://www.google.com/goto?url=CAESUwHEIkXXxRJJejESVFbyVTy5YEjLHrw5Kyk5ViLCCnsIRJ2R-Z7JFvXrEJyOObZwZmINLqDBJ6DSgcwIZUtq0R7KhSGKuufJdO2yWFezZbme6J9s&gsessionid=GLX_cEJQ4UoP6_9rTINZTbDwIvLw-l0xr3FHWjgZx_K2pYdOKO8l4A)  
  <sub>Howl.Link, 21 hours ago</sub>  
  Sector Review (Using State Street SPDR ETFs). The AI Stock Sell-off has brought the S&P 500 down to up only 3% YTD. The S&P 500 is up only 3.43% YTD;...
- [Biotech Stocks Face Major Drug Data and FDA Deadlines](https://www.google.com/goto?url=CAESdwHEIkXXZTIk6LTiFhZiipkoblLb26-O_xnN6NmNb-6XvQOiFxqvMuD6yd0lA5Fg2vq2oNgQ0zjYwyE6eRenImDYNks1EkMMg82iHTm4siy-SgknWOkY5H7w4ebGy-wl0NaIWDtGVWukJ6nU11mMpU6zWKKRDlZR&gsessionid=GLX_cEJQ4UoP6_9rTINZTbDwIvLw-l0xr3FHWjgZx_K2pYdOKO8l4A)  
  <sub>Demokratis.co.id, 24 hours ago</sub>  
  Biotech stocks face major clinical trial disclosures, Pfizer's 2027 financial outlook and two FDA decisions as investors monitor the pharmaceutical sector.
- [Sellas Presents SLS009 Results as Biotech Stocks Slide](https://www.google.com/goto?url=CAESdwHEIkXXYMlowM-RI3oNfFJxW5MHS-RZ0dKx1pl-ZLhDDjCxP8vGQRF2sEFaUR9508oM33Pryu5LZYZ5Akr_I9Ktdc6VwVzQbRGBiCvXF4y4jfDA7Z3hJnCjxjHEd3_ux2LClEaW7pAkodljCo65133yf1Bdx76S&gsessionid=GLX_cEJQ4UoP6_9rTINZTbDwIvLw-l0xr3FHWjgZx_K2pYdOKO8l4A)  
  <sub>cwibc.co.id, 24 hours ago</sub>  
  Clinical developments and regulatory decisions are drawing attention across the biotechnology sector as investors assess new treatment data and upcoming...
- [Sellas Presents SLS009 Leukemia Data as Biotech Stocks Slide](https://www.google.com/goto?url=CAESeAHEIkXXVLtwHhzstBmFufHh0YFzdifVRUlQ_XdnKC60j-glpowyGCMxV8c86t641lCh8d5Rt6sHKPieHS6JAESWfvFsAJtEnKUNl4KZtU95ckjX_ocIpdQam_n-9fLeXaqTeQtMXkmp6BQAM_rjLJ4CJA58t8L3OQ&gsessionid=GLX_cEJQ4UoP6_9rTINZTbDwIvLw-l0xr3FHWjgZx_K2pYdOKO8l4A)  
  <sub>BeritaJejaring.co.id, 24 hours ago</sub>  
  Sellas prepares to present Phase 2 SLS009 results showing a 34% response rate in difficult-to-treat AML patients as biotech stocks face market pressure.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 156.37 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 155.62 (+0.5%), 50d 153.40 (+1.9%), 200d 146.06 (+7.1%); 50d above 200d
Momentum: RSI(14) 50.3 | MACD 1.330 vs signal 1.732 (histogram -0.403)
Returns: 1d +0.3% | 5d -0.8% | 1m +3.9% | 3m +1.4%
52-week range: 118.78 - 169.55 (now 74.0% of the way up)
Volatility: ATR(14) 4.28 (2.7% of price) | annualised 20d 36.7%
Volume: 0.12x the 20-day average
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
Three-year record: +25.9% a year | beta to the market 0.87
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
Ratings by weight: buy 44.4% | hold 55.6% | sell 0.0% (mean 2.37 on a 1=strong buy to 5=strong sell scale)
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
Share count change: 1 week: +5.2% (533.97M) over 7d | 1 month: -3.8% (-428.22M) over 31d
Shares outstanding: 69.46M | fund size: 10.86B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Homebuilders ETF (XHB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XHB/)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  State Street SPDR S&P Homebuilders ETF (XHB) · -3.79% · -3.74% · -8.68% · -4.57% · -8.93% · 17.57% · 114.47%. Key Events.
- [Is Housing About To Break The Labor Market?](https://seekingalpha.com/article/4977681-is-housing-about-to-break-labor-market)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  The bear case for housing: November 2026 sales fell to 3.87 million; homes under construction are down 30% from peak, with residential payrolls down 3%.
- [iShares U.S. Home Construction ETF (ITB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXYolqEZC9I-W1UgoDamzDfAWu4jhxsPI4imvfzr-dZD4D0t-zR3CQBmynQk0Mo40z5Bjsmb5xxGcPrTC4puEKfJmblvb72cXxsUs2RoKdm5kcdG9DcuW4eLIQvFiE-A&gsessionid=pUvNVPEs6ECklNp41Xkzz50FVnmYshquFQ9u7kRm5zsyfOvFIDtdmw)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  Find the latest iShares U.S. Home Construction ETF (ITB) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 98.57 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 101.04 (-2.4%), 50d 99.87 (-1.3%), 200d 103.09 (-4.4%); 50d below 200d
Momentum: RSI(14) 44.2 | MACD -0.217 vs signal 0.294 (histogram -0.511)
Returns: 1d +0.3% | 5d -2.4% | 1m -3.4% | 3m +1.8%
52-week range: 92.84 - 121.36 (now 20.1% of the way up)
Volatility: ATR(14) 2.62 (2.7% of price) | annualised 20d 30.2%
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
Three-year record: +5.2% a year | beta to the market 1.24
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
Weighted price target: +5.7% above the current prices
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
Share count change: 1 week: +2.3% (34.22M) over 7d | 1 month: -4.6% (-72.60M) over 31d
Shares outstanding: 15.36M | fund size: 1.51B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [JPMorgan and Jefferies Slash 2027 S&P 500 Targets as Kevin Warsh's Fed Clouds the Outlook](https://news.futunn.com/en/post/1007400866/jpmorgan-and-jefferies-slash-2027-s-p-500-targets-as)  
  <sub>富途牛牛, 4 hours ago</sub>  
  ByJules Rimmer Why Wall Street's bullish 2027 stock-market forecasts are starting to crack before the new year even begins JPMorgan and Jefferies decided...
- [My ETF Leader And Laggard Predictions For 2027 (NYSEARCA:SPY)](https://seekingalpha.com/article/4977617-my-etf-leader-and-laggard-predictions-for-2027)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  State Street sector ETFs: XLV, XLP and XLI could lead in 2027; up to 50 basis points of Fed hikes may pressure utilities and materials.
- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXX9P10b8dIaeS8QCQk-a3KGwRSSwMF1NI8KqBLuXHNQJ-uXOBvdg1VICawbQIkUBQs1_-eNx8d4g0iwS6T-z4Ze2orE8YvHzbnCVUDCumdp8zRzI3VexplR-qZ-bFY-A&gsessionid=HA1KQbl8opprBeEgPP1fHJYx4-UcZSvTi8I1fi2thf2XBk5WwuA6Bg)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest State Street Communication Services Select Sector SPDR ETF (XLC) stock quote, history, news and other vital information to help you with...
- [Stock Market Today: Wall Street Sinks at Midday, Anthropic Bucks the Selloff Ahead of Oracle Earnings](https://www.google.com/goto?url=CAESnwEBxCJF17x0ln-3kejHiarCHSc9FZEyp5FW4iLRRgPXxJDg98yuyzlfWpaJnuE3TXEeXPc_45o6yZeMZBNrUHq8pwexKqApG_ck0bmgIaY8A3bXOAs3UCWRheRrRgHsnzVFsfQ9cJe5JdN724oe_J-pvHmQFd2LcJ3Dow40P2CyH_vRdnFFGs9Uoh7UhWGiPMNYf5LnDSsFoa8Hi1FQ6p0&gsessionid=HA1KQbl8opprBeEgPP1fHJYx4-UcZSvTi8I1fi2thf2XBk5WwuA6Bg)  
  <sub>Benzinga, 21 hours ago</sub>  
  U.S. stocks fell Monday as AI funding concerns, Iran tensions and high rates weighed; tech and financials led the declines.
- [FDIS: Consumer Discretionary Sector Dashboard For December (NYSEARCA:FDIS)](https://www.google.com/goto?url=CAESyQEBxCJF1wKToVl4634IEnVMDd1jhgc7YU5U_q6ktS1fif-mkTCa54liJG9RqcVzUcvymhR9weEP_fk1Bml5B2QFbebwYgrpfn2IrZaTkFypXJYpPk3ihOZTpS2qdJCaiWKqItRdNjULfxwgaYdxNjn1hrB8ERSlJMXyRVM5u9507Qmjr1-lTrtsVAQZDvOJLsMpKUhkw5IBgcu-iSQQtoBo6curvB9kvgV64xmOEvetkQnoKwi2uHIOOA-dTUtI-wdDTCojZvQ4qhc&gsessionid=HA1KQbl8opprBeEgPP1fHJYx4-UcZSvTi8I1fi2thf2XBk5WwuA6Bg)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  Consumer services remain significantly undervalued against 11-year averages, with excellent quality, despite a deterioration in the value score.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 49.23 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 50.75 (-3.0%), 50d 51.17 (-3.8%), 200d 51.08 (-3.6%); 50d above 200d
Momentum: RSI(14) 39.4 | MACD -0.412 vs signal -0.146 (histogram -0.267)
Returns: 1d +0.3% | 5d -3.7% | 1m -5.7% | 3m -2.2%
52-week range: 45.00 - 53.90 (now 47.5% of the way up)
Volatility: ATR(14) 0.98 (2.0% of price) | annualised 20d 26.9%
Volume: 0.11x the 20-day average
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
Three-year record: +8.6% a year | beta to the market 0.72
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
Weighted price target: +14.4% above the current prices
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
Shares outstanding: 71.92M | fund size: 3.54B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLC/)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  State Street Communication Services Select Sector SPDR ETF (XLC) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS,...
- [These three communication services stocks have attractive valuations heading into year-end](https://seekingalpha.com/news/4682466-these-three-communication-services-stocks-have-attractive-valuations-heading-into-year-end)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  The bull case for Charter Communications, Lumen Technologies and Nexstar Media Group: all earn A- valuation grades from Seeking Alpha's Quant system.
- [The Crash May Only Be Getting Started: 2 ETF Moves to Make Before the Next Leg Down](https://www.google.com/goto?url=CAESsgEBxCJF17SVe-CCt8U_xq-5yRMNU6OTv5Os1kItr_7whgWltWJSRkKJgUW0-VvTwam7Bl-3Z25BoGhytz40GShad9nWVW7wec9Z2GanmWTY7QDwA447pia_R05FVzCfe_cDepWm4vSB-kDIelb9wv6gDnD7KtZcslVGnAEADHvBJWu8ccmwrbd7KVGLyFpcuTS4MCA5ZDCAwu9s2chhAi-vxQZU_ajURQHWYcTyD-uoikWw&gsessionid=7bqGRVxGnPJGmIul-H8n4SSlNYmEjXl093fZW-MN5aGMSMF_tZixgg)  
  <sub>MarketBeat, 2 hours ago</sub>  
  Small put hedges on communication services and an equal-weight biotech ETF offer a 2-part plan to ride out a deeper sell-off and position for a 2027...
- [My ETF Leader And Laggard Predictions For 2027 (NYSEARCA:SPY)](https://www.google.com/goto?url=CAESkgEBxCJF13fPLCvm71mZ_iWCoczPWVZYVZlHZet6XkCCx2CPJrMNzbCuYuF0qXx22uoE7sA6psc5bfEpT6hHU8BV9rqABHlPYjZUhiDIjSEdMRwqzKEkSRWPmIXfcHV56ESqTYDOm6hMmRu998qQthvvE1T1Rh9jaFmEbJ6dOxyNrlTK60AUNx-3KfHxnn8C13g3gg&gsessionid=7bqGRVxGnPJGmIul-H8n4SSlNYmEjXl093fZW-MN5aGMSMF_tZixgg)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  State Street sector ETFs: XLV, XLP and XLI could lead in 2027; up to 50 basis points of Fed hikes may pressure utilities and materials.
- [A Peculiar Sort of Tech Correction](https://www.google.com/goto?url=CAESegHEIkXXWyfT0MYoS1o7jG1mAbfof_X1rr99nwiUJLSJg72Z3-vjrjJz5rTdAYD-NDp9V9mWviXFAUX7rKYhiNeBq4lty8AnzfNa1CZO6UpqmvvvCHzBLmpoR5Al-WzNuThljBmwRx3w7Yn3wHrZadlkaO7gEy_SQH1m&gsessionid=7bqGRVxGnPJGmIul-H8n4SSlNYmEjXl093fZW-MN5aGMSMF_tZixgg)  
  <sub>Money & Markets, 20 hours ago</sub>  
  Last week was strange for a market correction that started over AI jitters. Meanwhile, the real pain was in sectors that had been thriving...
- [Stock Market Today: Wall Street Sinks at Midday, Anthropic Bucks the Selloff Ahead of Oracle Earnings](https://www.google.com/goto?url=CAESngEBxCJF169vDXxAeUaQ7skyLNNM77Q52_ExNVt_7r0dNcq86-2u4x_rJCUmUtW5hTLfRb_FaqHGYOPe7Sv4L2Srt_Gn7SvElsBBfjIMtUI5uLUGds9U96-xfQPeaHS-_6vG673PRigtnV1d4KtgqWIL9eEaIcQRAet3zUbrdWUyrRoEx_Vs8nYn6Nsw6tfrlgwhjipp2zdQhSd4HYs4tg&gsessionid=7bqGRVxGnPJGmIul-H8n4SSlNYmEjXl093fZW-MN5aGMSMF_tZixgg)  
  <sub>Benzinga, 21 hours ago</sub>  
  U.S. stocks fell Monday as AI funding concerns, Iran tensions and high rates weighed; tech and financials led the declines.
- [Midday: utilities alone hold green, bonds catch a bid and two more banks start Anthropic](https://www.google.com/goto?url=CAEStQEBxCJF13CZvF3t2cuQxpmhQ_rk6fin9-j11Xwp0LsARv-gFYqnm_qG5TiSWz0kplXhXwm1GcIDXInZY59VQRC_p6CKcrodZCVCnQL7riB_Lpr8g1wH-7CGxz18J6NkupNidceLXtTptj1fHquUpaM7cHXb8gaG0z1nsj81d64ELoKXirVfdCJMonTSaV5vLqK-DUU-xIgqnQLfxkEtSF7MjZoY2pI1XVmpjXTJ5yPrVtPEc4Z8&gsessionid=7bqGRVxGnPJGmIul-H8n4SSlNYmEjXl093fZW-MN5aGMSMF_tZixgg)  
  <sub>Quantisnow, 12 hours ago</sub>  
  Utilities are the only advancing sector at midday on Dec. 14, with XLU up 1.04%, while XLC's 1.77% drop is the worst of the 11 as Treasuries rally and...
- [Meta Stock Slides After Weekend Outages, Wells Fargo Target Cut](https://www.google.com/goto?url=CAEStgEBxCJF1ycxO1MOxvKgVdHF1KNydO0TZKKh4D0mS5AHCQAxiBT5c27_0j91Zu5arLVQoNmGXO-iLciw3ljzQ8T0VfIfUw7pmobhGbEHTeGVoMDmUSBcK6DRv2iDZDEuvBcvGPz1JHpexZmmisz9FG41z-dcYnUmq5jDrcslt4fgjZDGlonpabjWjSs7ca_MKcbr4QbcwoI0VMYTxT0jwYUeU4ESwChic4CkFwP1kZPfB06bQITLng&gsessionid=7bqGRVxGnPJGmIul-H8n4SSlNYmEjXl093fZW-MN5aGMSMF_tZixgg)  
  <sub>Benzinga, 21 hours ago</sub>  
  Meta Platforms Inc. (NASDAQ:META) shares are falling Monday after Wells Fargo trimmed its price target. Weekend outages disrupted Instagram, Facebook and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 109.50 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 107.69 (+1.7%), 50d 107.46 (+1.9%), 200d 111.43 (-1.7%); 50d below 200d
Momentum: RSI(14) 53.3 | MACD 0.985 vs signal 0.804 (histogram 0.181)
Returns: 1d +0.6% | 5d -2.0% | 1m +0.7% | 3m -3.1%
52-week range: 99.90 - 120.08 (now 47.6% of the way up)
Volatility: ATR(14) 2.37 (2.2% of price) | annualised 20d 27.5%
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
Three-year record: +18.0% a year | beta to the market 0.80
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
Weighted price target: +28.7% above the current prices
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
Share count change: 1 week: -1.4% (-308.09M) over 7d | 1 month: +3.1% (671.50M) over 31d
Shares outstanding: 205.49M | fund size: 22.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [3 ETFs That Hold ExxonMobil In Very Different Ways](https://finance.yahoo.com/markets/stocks/articles/3-etfs-hold-exxonmobil-very-181251274.html)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  You might like ExxonMobil Holdings for its global reach and income potential, but owning the stock directly means living with its specific business risks...
- [SLB Wins 3-Year Venezuela Contracts: ETFs in Focus](https://www.nasdaq.com/articles/slb-wins-3-year-venezuela-contracts-etfs-focus)  
  <sub>Nasdaq, 24 hours ago</sub>  
  SLB's Venezuela contracts could boost its business and benefit ETFs with significant SLB exposure.
- [SCHD Has Lost The Juice (Rating Downgrade) (NYSEARCA:SCHD)](https://www.google.com/goto?url=CAESjAEBxCJF15z3BwDu0ycCXL5y6V-OfjpoV1HUCG_azGX4QKtU3dwZxt4IUYKfJ7mfex3pfz3R6ya0V9lH7GpvpahGyuwntbe4o9QUM3Y3vyZoY9iQebIjiSak1AXnlRlgfnTTewJo3PI7r0MzzxDkBKy360IlL5XG8S7jgI2ZrV57rz0JIHg3k2_rbYh6JA&gsessionid=ZIjGwsKMYn3t5VcHf7RHX9MkpR9c30HsxKIfyaKWE4bEDQY4BHTegg)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  SCHD's year-to-date outperformance over the broader market is set against weaker grounds for expecting the dividend ETF to keep outperforming.
- [3 Funds With Oil And Gas Exposure As Saudi Attack Reports Lift Crude](https://www.google.com/goto?url=CAESjAEBxCJF101uBIN96xLhVjJtF4Giw30xdQpF4ITYQTxxNcYcPrkyD0k3fpJmXbkwOogR-IppZiCjxGQ6JUXkjvZbrgoWSme7Ce6fyGizb9U2A1hY-nZ-lznpCwaufKPAjsx9j1_k4pzi3JQGGosQj0aEljPtxEwopxZNNbJtBpKzSiE9N4GHzt3cPBiprg&gsessionid=ZIjGwsKMYn3t5VcHf7RHX9MkpR9c30HsxKIfyaKWE4bEDQY4BHTegg)  
  <sub>Yahoo Finance, 24 hours ago</sub>  
  Two funds can wear the same energy label, yet one like XLE has more than 90% in oil and gas, while GNR keeps most of its money in metals, agriculture and...
- [My ETF Leader And Laggard Predictions For 2027 (NYSEARCA:SPY)](https://www.google.com/goto?url=CAESkgEBxCJF191Lv66WweifthVC_cFGuxdAXZmoUE6AoejxE9-7RqBACeEsnwiXbfpGCvzPVGIKigkbxMbITJJ1RGU4NNe3IBEi3fgpAmQ26ivh7KPpjkiRgGG9vs7EeFwFMqyuciFkKNSaMqfXDNGs-dVzMssrH9txl4OBZFYq7__dwOgE2-vE89pZ0UJGrTJMUDeyKw&gsessionid=ZIjGwsKMYn3t5VcHf7RHX9MkpR9c30HsxKIfyaKWE4bEDQY4BHTegg)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  State Street sector ETFs: XLV, XLP and XLI could lead in 2027; up to 50 basis points of Fed hikes may pressure utilities and materials.
- [Stock Market Today: Wall Street Sinks at Midday, Anthropic Bucks the Selloff Ahead of Oracle Earnings](https://www.google.com/goto?url=CAESngEBxCJF12jVMD6g7_l_zXEkgqGAPNjsd24-uAZzl_OXxPdLLmxep61P3ql6FPzNcsjNnS9Vk4fCAnrGPhnQP7HBCsC5XSFX6KhwMLGtEmdBORmhjbvFz_kw0h0xDe-2GOW_jhnDw0TRFkiS5HdHywEVHi-qKVQnVGbN35hi7-CFwwBOKukKfWGOBWks1GajrbkFs8G1nV2EtsJ9PaI2DA&gsessionid=ZIjGwsKMYn3t5VcHf7RHX9MkpR9c30HsxKIfyaKWE4bEDQY4BHTegg)  
  <sub>Benzinga, 20 hours ago</sub>  
  U.S. stocks fell Monday as AI funding concerns, Iran tensions and high rates weighed; tech and financials led the declines.
- [‘Now not the time to invest in value stocks,’ says Matrix Asset Advisors’ David Katz (IVE)](https://www.google.com/goto?url=CAESsQEBxCJF14RjlimzdF3pOZlN7pN95Gf8_tA5z-l9ytG_hQcY8m0khi6_8ZFUFbgaLDHcufEqBaWU7W-CnRuJKvH36FX0B_0ov6LSL2a4vUYxnpuxBmUOhlN-6u4A0lUjfjRHWCo6UGQ2Eem80xbctbnsleHq9dD1-PMZ3jyVKrQfjNzxrzu1poTHu2xfoXVV1dMmt2crGiTAGrDqBITVOy2wvrKoRek6n6aAjyMkDSIRnec&gsessionid=ZIjGwsKMYn3t5VcHf7RHX9MkpR9c30HsxKIfyaKWE4bEDQY4BHTegg)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  Matrix Asset Advisors' David Katz says growth stocks offer a better opportunity than value, with their P/Es near parity at 17.2x and 16.9x.
- [Analysts skeptical as Trump seeks deal to ship U.S. crude oil to China for refining (USO:NYSEARCA)](https://www.google.com/goto?url=CAESsgEBxCJF1218a_kvVAv6zLtOWDkVhTLdgVaWbIw_V7nolksMIGLDOtHir8_-o0pyre_gm2gXbp6uE2Yv7m-uuKg1KGdixYP3yyU0MIQyyZj1wiAhMAMyhXEvfKWVYntknM-NBZp4hJZi3S6TEl-wmA1ekGil7kHVx8lXHTT6qeF6Bawns1NpjEmU8pKClPmtI0SmTEwJnNMmaXVn5iMdEdpnPSLVZ6ADk3kvPJtkJPFSm3db&gsessionid=ZIjGwsKMYn3t5VcHf7RHX9MkpR9c30HsxKIfyaKWE4bEDQY4BHTegg)  
  <sub>Seeking Alpha, 14 hours ago</sub>  
  President Trump said he is working on a deal to send US crude oil to China for refining, a move that would mark the first such shipment in nearly two years;...
- [Saudi says crude production tumbled 12% in November amid escalating attacks (CL1:COM:Commodity)](https://www.google.com/goto?url=CAESqwEBxCJF1zpVNwnLBo6fh-0UtsAo5t430CfjIm8gGP2YPQaQuY-dDTmUeVIsUO-c5_MIAQ8oAqca_nAw-BuWQ7kf9lCwm1afw5SyKBrH7MaW0cZk_PMgYZ_onKrf41iynWQsw4GBzjs75Ruc36ME4uvSJ-NMqpr0ywhaC6oTZFwW_n_Ng3ArG5vA1Jvcchfh88y8nQ1tLlVOd4Dbke12TE5ZM6rXGr4Q1mkMVvs&gsessionid=ZIjGwsKMYn3t5VcHf7RHX9MkpR9c30HsxKIfyaKWE4bEDQY4BHTegg)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Saudi Arabia said its crude production fell 12% last month from the wartime peak reached in October, as escalating attacks on shipping and Houthi strikes...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.17 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 61.43 (-5.3%), 50d 64.18 (-9.4%), 200d 60.27 (-3.5%); 50d above 200d
Momentum: RSI(14) 30.4 | MACD -1.144 vs signal -0.808 (histogram -0.336)
Returns: 1d -0.2% | 5d -7.2% | 1m -10.5% | 3m -9.2%
52-week range: 43.81 - 70.02 (now 54.8% of the way up)
Volatility: ATR(14) 1.34 (2.3% of price) | annualised 20d 24.3%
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
Three-year record: +16.2% a year | beta to the market -0.04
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
US inventories, week ending 2026-12-04 (published the following Wednesday)
  Crude oil: 424.6 million barrels, +2.4 on the week (a build), 56% percentile over 52 weeks
  Petrol: 223.2 million barrels, +4.4 on the week (a build), 63% percentile over 52 weeks
  Diesel: 112.7 million barrels, +5.9 on the week (a build), 67% percentile over 52 weeks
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
Weighted price target: +23.4% above the current prices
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
Shares outstanding: 186.42M | fund size: 10.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [My ETF Leader And Laggard Predictions For 2027 (NYSEARCA:SPY)](https://seekingalpha.com/article/4977617-my-etf-leader-and-laggard-predictions-for-2027)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  State Street sector ETFs: XLV, XLP and XLI could lead in 2027; up to 50 basis points of Fed hikes may pressure utilities and materials.
- [Year-end stock picks: Financial companies with A or better valuation grades (XLF)](https://seekingalpha.com/news/4682242-year-end-stock-picks-financial-companies-with-a-or-better-valuation-grades?utm_source=feed_news_all&utm_medium=referral&feed_item_type=news)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Seeking Alpha's Quant system gives five financial stocks its top A+ valuation grade, while 12 others earn A grades heading into year-end.
- [State Street SPDR S&P Biotech ETF (XBI) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXNONWib7tGtWf0ThS0EoaUq9u3AIr3pyl7WPq0xUzbN57dHPQfF12TaMYlYC1zPDXAHaq9v8L_HoI63LQc_7vrx0BCer6dq1EMx9uQ0SN9gYH0_23R00fbXc2C7XcSw&gsessionid=rH6x_5zYgAeU0Gwi5PQ4WuLU0cqdEmIpXGUDw9UCacOo3AveT-8fFw)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  Find the latest State Street SPDR S&P Biotech ETF (XBI) stock quote, history, news and other vital information to help you with your stock trading and...
- [Stock Market Today: Wall Street Sinks at Midday, Anthropic Bucks the Selloff Ahead of Oracle Earnings](https://www.google.com/goto?url=CAES2AEBxCJF13FRbeFT-Wfqp4cHXGo9ALNeIwWO-_xtirN0zQ2KUQhSEV6wEhLSE3RMhua_tJMXJM_Dw1DHYZzuzwal4h23ymEDs32m0PL09AmI-a3y-_DQ7lXKd9W4g-5PjHdUXngt4F9rdNwjNQZ_PgKm7vS10tmWFZT9WtND_N5MvR7q2UN_rBEsTYA8gwuxM35VPGWMg67vgtYSz_S_67ZVQXjbdarl9CikyM4teVxMr110C5N5DvhENqGUfC8IHBcUvXJUypkQ7ywC6T_kj24HHmIYuUi-zNQ&gsessionid=rH6x_5zYgAeU0Gwi5PQ4WuLU0cqdEmIpXGUDw9UCacOo3AveT-8fFw)  
  <sub>NewsBreak: Local News & Alerts, 20 hours ago</sub>  
  U.S. stocks reversed early gains and fell further by midday Monday , with all three major averages in the red. Investors weighed renewed concerns about how.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.48 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 55.90 (-4.3%), 50d 56.19 (-4.8%), 200d 54.31 (-1.5%); 50d above 200d
Momentum: RSI(14) 31.5 | MACD -0.639 vs signal -0.269 (histogram -0.370)
Returns: 1d -0.3% | 5d -5.1% | 1m -8.9% | 3m -4.4%
52-week range: 47.81 - 59.20 (now 49.8% of the way up)
Volatility: ATR(14) 0.90 (1.7% of price) | annualised 20d 18.2%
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
Three-year record: +16.1% a year | beta to the market 0.57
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 883.44M | fund size: 47.25B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Technology Select Sector SPDR ETF (XLK) stock price, news, quote and history](https://au.finance.yahoo.com/quote/XLK/)  
  <sub>Yahoo Finance Australia, 16 hours ago</sub>  
  State Street Technology Select Sector SPDR ETF (XLK) · -2.57% · -10.04% · -17.10% · 6.40% · 6.61% · 80.81% · 845.43%. Key events. Baseline.
- [My ETF Leader And Laggard Predictions For 2027 (NYSEARCA:SPY)](https://seekingalpha.com/article/4977617-my-etf-leader-and-laggard-predictions-for-2027)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  State Street sector ETFs: XLV, XLP and XLI could lead in 2027; up to 50 basis points of Fed hikes may pressure utilities and materials.
- [Stock Market Today: Wall Street Sinks at Midday, Anthropic Bucks the Selloff Ahead of Oracle Earnings](https://www.google.com/goto?url=CAESnwEBxCJF12b4625dXQNYTWbeyy1iVI_2hydrotha4oQfw44NiExC8BTDujV41Apxkxj5zWGys9nvIj7smNdf3g-nbJBVZSSGKftjsZZ9erIj7GI_Ob3CXMt81x9_8bOiAkEkyHMXb2epYGksH6X_-BYGu5mwLHhWI71u8S12pSA1Odx3M8PHdHlXiGZrZ5hTYl2xKpFrRblefddazHRJkTY&gsessionid=jvmSs4cYrHvbUs5A1CqtPoK487MyVOVQc6wLGoo7DJdvknXHjhwRmA)  
  <sub>Benzinga, 21 hours ago</sub>  
  U.S. stocks fell Monday as AI funding concerns, Iran tensions and high rates weighed; tech and financials led the declines.
- [Sector Review: Surveying The Damage From AI And Technology Stocks After A Volatile Week - TalkMarkets](https://www.google.com/goto?url=CAESUwHEIkXX_KaKNyamAvRhLpdbatdbCduTv0NPvFoTC_TcZhl7sTnW8Ni6Dp5T4D2ahVW__pavOFQlxSlZWJ_KvrgLzigtqAj_K7gpnjKeBrCWel7H&gsessionid=jvmSs4cYrHvbUs5A1CqtPoK487MyVOVQc6wLGoo7DJdvknXHjhwRmA)  
  <sub>Howl.Link, 21 hours ago</sub>  
  Sector Review (Using State Street SPDR ETFs). The AI Stock Sell-off has brought the S&P 500 down to up only 3% YTD. The S&P 500 is up only 3.43% YTD;...
- [State Street SPDR S&P Biotech ETF (XBI) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXygwo2aI6h4-JTY2TAI4Nqpucsi0yh15Ipr0ydo_jG2U6ehg43Jtng5ifUGG8BxFDDqFCRL77Bm-xrEG8cI0dCKDQ1XI8aV5Y1hq-IqF56Xak0e0OFSzxqI1apzG0zQ&gsessionid=jvmSs4cYrHvbUs5A1CqtPoK487MyVOVQc6wLGoo7DJdvknXHjhwRmA)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Find the latest State Street SPDR S&P Biotech ETF (XBI) stock quote, history, news and other vital information to help you with your stock trading and...
- [ETF Inflows Top $2 Trillion for the First Time](https://www.google.com/goto?url=CAESjwEBxCJF1yXRgdThaZbWvXzqLmSivzdDFnVKQ5AptTMREsXQprxkyYBZo4rgBxe0qW0qvg0bWnWaxx9WapoigEOeiwMAGjYyou6IYrmzFbUH7OsKQO7P9PAK20Qv4hVQBIxA_NbILDMBbK05u4F80w0Yl_kD57yN0LyDcvsgmzAcb8EzjfpCNbwKXLaMzYBLXw&gsessionid=jvmSs4cYrHvbUs5A1CqtPoK487MyVOVQc6wLGoo7DJdvknXHjhwRmA)  
  <sub>ETF.com, 20 hours ago</sub>  
  Investors added $67.3 billion to ETFs last week, pushing 2026 inflows past $2 trillion for the first time ever with three weeks left in the year.
- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXe-An0LWi_l0rkJQctSJdYlXu8g_RUUb2B857HLx1rL17RLp7x9bsnQhlYHkmOzMdkkJzCOt9tMOkJyCJHlOwSKfRCXGreV330IEr8y3S2ZF7hGfhJIMNfcFCqMnbmg&gsessionid=jvmSs4cYrHvbUs5A1CqtPoK487MyVOVQc6wLGoo7DJdvknXHjhwRmA)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest State Street Communication Services Select Sector SPDR ETF (XLC) stock quote, history, news and other vital information to help you with...
- [State Street SPDR S&P Homebuilders ETF (XHB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXX37OG2xE7FGrbREBdK2HclgC9zHDyN-_sNoftkyFOliZl2CutQDTQwkXsJF2IPvs-soQr9fWjwDmPnxq_d4Ubi9MaZvYC2YuYpyrZL8DTSAFvm_GK93bGQIJn83HgwQ&gsessionid=jvmSs4cYrHvbUs5A1CqtPoK487MyVOVQc6wLGoo7DJdvknXHjhwRmA)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Find the latest State Street SPDR S&P Homebuilders ETF (XHB) stock quote, history, news and other vital information to help you with your stock trading and...
- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXh3G3YyiKoxjnb-pKHVQ8nGiuc5sFg7HuGjfy4qV2r9whC4v2WdVvKFaSn8TbZ1bO6_VDJBkP4QByBUsH2CPVI9OM_pV4AMOFMlGl4cAN62hrgWROdMgnJoGFUBOqiQ&gsessionid=jvmSs4cYrHvbUs5A1CqtPoK487MyVOVQc6wLGoo7DJdvknXHjhwRmA)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest iShares Expanded Tech-Software Sector ETF (IGV) stock quote, history, news and other vital information to help you with your stock trading...
- [iShares U.S. Aerospace & Defense ETF (ITA) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXszdlKxs-XTOXB4D3H0BIoS6moBZ1ztegtIDNylV2-ZUP8IJNWBAsoMvgJBjsfeZ2YFlZ4iTa0Tkc40VwLZkcOuzXVAIVlWZ3hfWkZOYqvYRipKQm7NkB1LvTXP8A-w&gsessionid=jvmSs4cYrHvbUs5A1CqtPoK487MyVOVQc6wLGoo7DJdvknXHjhwRmA)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  Find the latest iShares U.S. Aerospace & Defense ETF (ITA) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 162.11 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 165.15 (-1.8%), 50d 166.86 (-2.8%), 200d 172.57 (-6.1%); 50d below 200d
Momentum: RSI(14) 42.5 | MACD -0.838 vs signal -0.333 (histogram -0.505)
Returns: 1d -0.0% | 5d -2.8% | 1m -3.9% | 3m -3.9%
52-week range: 153.53 - 186.51 (now 26.0% of the way up)
Volatility: ATR(14) 3.17 (2.0% of price) | annualised 20d 27.9%
Volume: 0.08x the 20-day average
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
Three-year record: +15.7% a year | beta to the market 0.97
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
Weighted price target: +27.1% above the current prices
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
Shares outstanding: 136.63M | fund size: 22.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Technology Select Sector SPDR ETF (XLK) stock price, news, quote and history](https://au.finance.yahoo.com/quote/XLK/)  
  <sub>16 hours ago</sub>  
  State Street Technology Select Sector SPDR ETF (XLK) · -2.57% · -10.04% · -17.10% · 6.40% · 6.61% · 80.81% · 845.43%. Key events. Baseline..
- [2027 Market Outlook: Why I’m Preparing For Another Lost Year](https://seekingalpha.com/article/4977889-2027-market-outlook-why-im-preparing-for-another-lost-year)  
  <sub>3 hours ago</sub>  
  The bear case on the S&P 500: its 16.6x forward earnings multiple looks cheap, but earnings forecasts pose risks for a lost 2027..
- [Most undervalued technology stocks to watch before year-end (VGT)](https://www.google.com/goto?url=CAESnAEBxCJF181ZqqZ5psgFkPSbgoFCnThDAe0Jp0qrV4_U3ovJMHAH-gmPTnTqRWoO7Tk4SJEBnE2e7HuYK-wcVhrYc-Xgheqw_pOwiz7Ec8ieQ8hJa3V727G84X1H1iIaVAv2H3s9-JKCmWhNrZvnF3KNt8i0N8PwhLDhYXJ7S_9GGDUfHg5AyASlQFgBqQhf15IfKZkrt246msXgE_g&gsessionid=PApE0qgk06LXZGcg8sfHGdfkotD21jx3VnIzx4QTch6i5I1asYwkag)  
  <sub>4 hours ago</sub>  
  The bull case for IT stocks: seven companies earn Seeking Alpha Quant's top A+ valuation grade, including Micron Technology and Sandisk Corporation..
- [2027 Tech Sector Outlook: This Is The Time To Buy AI (NASDAQ:SMH)](https://www.google.com/goto?url=CAESlwEBxCJF14fKgRB2RSiuM4FE2mmW9RdJpS34aHlhkSyn6KISP7k0-svCW-U9uJnW2h1J26QMv8ZgyQoHlkZ4M8CPG26nEzjiDmEJVHrwqdCxdEhZoV-dYny4itj8BZIpkvV-OVeqOXiLY2KhaOe1aGFe8nbjNGpOAey2Jeva_IjaXh7aYwbQO1_6uok-GmivuRx6_g1pnle9&gsessionid=PApE0qgk06LXZGcg8sfHGdfkotD21jx3VnIzx4QTch6i5I1asYwkag)  
  <sub>16 hours ago</sub>  
  The bull case for Alphabet and Nvidia: Alphabet trades below 20x earnings with consensus growth above 20%, while Nvidia trades at 8x forward earnings..
- [My ETF Leader And Laggard Predictions For 2027 (NYSEARCA:SPY)](https://www.google.com/goto?url=CAESkgEBxCJF1_u2LGw5ti1MDX06xCreZuZfLege875ulJ1MU839D0JAGHreQQK56pAqg8qW60OiKK4l_cgrqjzIo5CD4YBYdskhklVJABiDBpFttqoFhTUmDARhXQ9r2tx5jF7EPmU5TuZ7iO2Zt0ideUzxFmRO5NGJRJ7UvOuZ_HGJkQzmgKIasAHUCwEkRbgD29IvFA&gsessionid=PApE0qgk06LXZGcg8sfHGdfkotD21jx3VnIzx4QTch6i5I1asYwkag)  
  <sub>24 hours ago</sub>  
  State Street sector ETFs: XLV, XLP and XLI could lead in 2027; up to 50 basis points of Fed hikes may pressure utilities and materials..
- [Use the market’s fourth-quarter slide to make these smart tax moves](https://www.google.com/goto?url=CAESjQEBxCJF1xM14T3cNqINIHn_DxwPTFljKyN4Ifgvujc3I9s9cbtKhBD0ZY-XGzao6b9FDW4ukfqG6OqR-kFLaqXhMWHAq8kQDy2FNqw1H4os5Opy9-dMcu-wYG1io1ZDDvSmNCiIhUugJ0_JNV2T948wq0dSHwhf8qomcUJF3p3rARKvbyg3yorUfaKOFe8&gsessionid=PApE0qgk06LXZGcg8sfHGdfkotD21jx3VnIzx4QTch6i5I1asYwkag)  
  <sub>18 hours ago</sub>  
  The S&P 500 is down 8% in the fourth quarter, but the news isn't all bad for investors..
- [Sector Review: Surveying The Damage From AI And Technology Stocks After A Volatile Week - TalkMarkets](https://www.google.com/goto?url=CAESUgHEIkXXyYgm6qYNw78JL1IVawayF8wwbm6A0_5yBk_Y4qND7XsceNBYFLZGz8qh12a80Ob54xF1IHxhnYmSuS6oFZCo-SYXfCNvtqyjW8_ab6s&gsessionid=PApE0qgk06LXZGcg8sfHGdfkotD21jx3VnIzx4QTch6i5I1asYwkag)  
  <sub>21 hours ago</sub>  
  Sector Review (Using State Street SPDR ETFs). The AI Stock Sell-off has brought the S&P 500 down to up only 3% YTD. The S&P 500 is up only 3.43% YTD;....
- [Hyperscalers Are Nearly Immune To Higher Rates (NYSEARCA:AIHY)](https://www.google.com/goto?url=CAESkgEBxCJF15dwuI8okrSgSI6Mb78ffPfNOFM-78DNocI61XToc9YNir0eTlPjAOzFQh7GNVlWnRCva5yqOx-XD5nlKzj0VjOzFmelwx_noM6IUcBL2gFYIs_ZRravT_l_Mrvx_Msj_zGjPbGDaHA43zPFASq4H-Y3t8POepchPs019nZvxIeLBuHCj1bRg3Jr-Z7UMA&gsessionid=PApE0qgk06LXZGcg8sfHGdfkotD21jx3VnIzx4QTch6i5I1asYwkag)  
  <sub>2 hours ago</sub>  
  I'm accumulating hyperscalers through ETFs: Microsoft, Alphabet, Amazon, and Meta have financing needs, but their cash generation and conservative leverage....
- [S&P 500 Slides 8% in Fourth Quarter as Tax Moves Gain Focus](https://www.google.com/goto?url=CAESagHEIkXXZjdY7lU10J_ohgGb9UlJj0AmWUkkOTkAvXi0X8IC-RwH4p1CRGpTkDz3sO8rtufVzE41Sil7TshDR5bjP8pcsFODacNFMMJuqTjqJIdwHlQByxZUSLYMMLVYg5EvnBlcvcVNCEw&gsessionid=PApE0qgk06LXZGcg8sfHGdfkotD21jx3VnIzx4QTch6i5I1asYwkag)  
  <sub>18 hours ago</sub>  
  The index's 2026 gain narrowed to about 2% by Dec. 14, while the technology-focused XLK ETF fell 20% since Sept. 30..
- [Stock Market Today: Wall Street Sinks at Midday, Anthropic Bucks the Selloff Ahead of Oracle Earnings](https://www.google.com/goto?url=CAES1wEBxCJF1-PmvR54TVWpvya0PWAjZ3onjpst3UwHaE0PL1F0AB7Hp2zKpUCnBJeWp9NV3siK58XDE_FvIeot1O3qwaplogdYNwfuik62PfQXAVKJCevWRo__PeSEyu3moXpciWsLmAclzlO-uBh55dL7bhQ8mSAXyD0BdwgAeVav71xojOR0oiTXnYxUr0i2lfMdPlfH-dAb3G6En7Fn4XM0VSkNFDA-oEhAOL6Bvtdrshq8VnHxU3KDhrMS7zhDlGqlq4tMh-_5j__AdEeAnynAhk8JIZ-kMQ&gsessionid=PApE0qgk06LXZGcg8sfHGdfkotD21jx3VnIzx4QTch6i5I1asYwkag)  
  <sub>20 hours ago</sub>  
  U.S. stocks reversed early gains and fell further by midday Monday , with all three major averages in the red. Investors weighed renewed concerns about how..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 153.91 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 159.33 (-3.4%), 50d 173.60 (-11.3%), 200d 172.79 (-10.9%); 50d above 200d
Momentum: RSI(14) 39.8 | MACD -4.773 vs signal -4.830 (histogram 0.056)
Returns: 1d +0.5% | 5d -3.5% | 1m -9.6% | 3m -16.3%
52-week range: 127.50 - 202.00 (now 35.4% of the way up)
Volatility: ATR(14) 5.49 (3.6% of price) | annualised 20d 52.8%
Volume: 0.07x the 20-day average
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
Three-year record: +19.1% a year | beta to the market 1.64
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
Weighted price target: +43.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 272.06M | fund size: 41.87B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [IYK: Consumer Staples Dashboard For December (NYSEARCA:IYK)](https://seekingalpha.com/article/4977745-iyk-consumer-staples-dashboard-for-december?source=feed_sector_etf_portfolio_strategy)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  The iShares US Consumer Staples ETF is a compelling alternative to XLP with a broader sector span, trading at 22.77 times trailing earnings versus 26.18.
- [Xtrackers Nikkei 225 UCITS ETF (XDJED.XD) Latest Stock News & Headlines - Yahoo Finance](https://ca.finance.yahoo.com/quote/XDJED.XD/news/)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Get the latest Xtrackers Nikkei 225 UCITS ETF (XDJED.XD) stock news and headlines to help you in your trading and investing decisions.
- [BetaPro Crude Oil Inverse Leveraged Daily Bear ETF (HOD.TO) Latest Stock News & Headlines - Yahoo Finance](https://www.google.com/goto?url=CAESagHEIkXXRu963tg1wVhQNNE0JIh24PAQQ3EX1e4k8YwgYscnBGeO1UoqTNIZiloQlaX50QR2SC1rHuPr3KSEuNddeVFUwx45MgrBOIJvvLDHP36J4HvjMeQSclwvOPvKKCO32zcZ3h6ec7Y&gsessionid=FFcEJJSMZ_7MtyfrNDozXr3uznO3tbjnpLvbLfcfSNDH5TBRzKARGg)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Get the latest BetaPro Crude Oil Inverse Leveraged Daily Bear ETF (HOD.TO) stock news and headlines to help you in your trading and investing decisions.
- [My ETF Leader And Laggard Predictions For 2027 (NYSEARCA:SPY)](https://www.google.com/goto?url=CAESkgEBxCJF11qrZEfPkvYOFhagngjmR4XczhARCEwmN36cYZagtmj4Ujm2I9ULAN79O-aNyR_MJ6SB_HIfx5WERm_w2HdIyFyCYUiFtpAXKVKVzqw6hKAZvO0Pu9mVQNj11P6jKblmhkh9fe8-sEk4QNukxa4yQojQf42iCUb08vo6crk_2ds_Nv-t6WdYb8_XYI7zXA&gsessionid=FFcEJJSMZ_7MtyfrNDozXr3uznO3tbjnpLvbLfcfSNDH5TBRzKARGg)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  State Street sector ETFs: XLV, XLP and XLI could lead in 2027; up to 50 basis points of Fed hikes may pressure utilities and materials.
- [SCHD Has Lost The Juice (Rating Downgrade) (NYSEARCA:SCHD)](https://www.google.com/goto?url=CAESjAEBxCJF1wD32gxaYw8poAko3Jz6OEyS1NS5MBbeBpY7z21YAvNRRsLi3rUiyz3f9LSRHa0JnYqtrb7YQhRBoQHdo63baR0UcIXwpHMqHbZDWw75TRisK3LIWjcA1nVQzaPhIGG3ltDvAbaUhLB02b3tZE9ffrmsQnx8dlyU_xdf8H_EC3gkJqe8rkf_hQ&gsessionid=FFcEJJSMZ_7MtyfrNDozXr3uznO3tbjnpLvbLfcfSNDH5TBRzKARGg)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  SCHD's year-to-date outperformance over the broader market is set against weaker grounds for expecting the dividend ETF to keep outperforming.
- [2 Consumer Staples Stocks Flash Overvaluation Signals After Powerful 2026 Rallies](https://www.google.com/goto?url=CAESygEBxCJF13owquhUq8fLeQbS83zb2UbqrOWhXZLtSi786MuyTP3vlfpgFmCzHwGIG2Erq_Z77YJATtaDrtRQAfjPDl2M5FBKYrs3x4gK2UAIqRGFH3rzPnPTSi5hvLGYKkChu_op9L5MDId5wBDmL7F48kqjB0UCezyrEy2G2TQtM0cdSMdMHqw4bvMfAPNh6St2PcMoDqgawVAP6-pI1eGNBo2KyZ3mlOWK_5kT3gm6UPJgeAM_QEj_pcO2TYxCaooiLLAsaT8wbsvx&gsessionid=FFcEJJSMZ_7MtyfrNDozXr3uznO3tbjnpLvbLfcfSNDH5TBRzKARGg)  
  <sub>NewsBreak: Local News & Alerts, 23 hours ago</sub>  
  Key Points Interested in The Estee Lauder Companies Inc.?
- [CVS Health, Pfizer among most undervalued healthcare stocks (XLV)](https://www.google.com/goto?url=CAESmwEBxCJF1wHxqV4Juoym6gGaY_yMKb6wg1lBymIrGI8jxFJKLMoC2-VISq31GEepdcFV5Cm5vbzBqz0Dljxl1atsFQ2K3v0KBzeiGsqXmMMxPpkMTGhdmacxZMy6UWPATOluvHnq0EPBXaMoIz-xoBoOYzu0O9J2EH37kuHIqeAIwIMIwbk0VFaOZlS_-bVwtCasRmiQbgCo3lOe0g&gsessionid=FFcEJJSMZ_7MtyfrNDozXr3uznO3tbjnpLvbLfcfSNDH5TBRzKARGg)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  Seeking Alpha's Quant system rates six healthcare stocks A- or better, led by Centene at A+; CVS Health and Harmony Biosciences score A.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.23 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 91.06 (-2.0%), 50d 89.26 (-0.0%), 200d 85.23 (+4.7%); 50d above 200d
Momentum: RSI(14) 43.4 | MACD 0.065 vs signal 0.558 (histogram -0.494)
Returns: 1d +0.2% | 5d -3.0% | 1m -3.4% | 3m +7.1%
52-week range: 76.62 - 92.68 (now 78.5% of the way up)
Volatility: ATR(14) 1.35 (1.5% of price) | annualised 20d 14.7%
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
Three-year record: +11.0% a year | beta to the market 0.35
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 210.17M | fund size: 18.75B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 42.53 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 43.44 (-2.1%), 50d 42.96 (-1.0%), 200d 44.14 (-3.6%); 50d below 200d
Momentum: RSI(14) 42.6 | MACD -0.120 vs signal 0.134 (histogram -0.255)
Returns: 1d +0.9% | 5d -2.7% | 1m -3.4% | 3m +2.9%
52-week range: 39.25 - 47.73 (now 38.7% of the way up)
Volatility: ATR(14) 0.65 (1.5% of price) | annualised 20d 17.2%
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
Weighted price target: +15.5% above the current prices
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
Shares outstanding: 163.27M | fund size: 6.94B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [My ETF Leader And Laggard Predictions For 2027 (NYSEARCA:SPY)](https://seekingalpha.com/article/4977617-my-etf-leader-and-laggard-predictions-for-2027)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  State Street sector ETFs: XLV, XLP and XLI could lead in 2027; up to 50 basis points of Fed hikes may pressure utilities and materials.
- [CVS Health, Pfizer among most undervalued healthcare stocks (XLV)](https://seekingalpha.com/news/4682140-cvs-health-pfizer-among-most-undervalued-healthcare-stocks)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  Seeking Alpha's Quant system rates six healthcare stocks A- or better, led by Centene at A+; CVS Health and Harmony Biosciences score A.
- [Sector Review: Surveying The Damage From AI And Technology Stocks After A Volatile Week - TalkMarkets](https://www.google.com/goto?url=CAESUwHEIkXXqjp0AYkX4J9rC0KePyStdpAq5UILPxbJ5QMZOCuI0yveWyoCFjK3ttxrroIbd3fHpnFqIdJ51YLVB6n4cmUS9wPc_5G4JyPwFZRj53v5&gsessionid=6eSgHmPaGujo4S7BU8Swnh07aWIxZl1BButpTdD7v5EWK9cYRmFU6w)  
  <sub>Howl.Link, 21 hours ago</sub>  
  Sector Review (Using State Street SPDR ETFs). The AI Stock Sell-off has brought the S&P 500 down to up only 3% YTD. The S&P 500 is up only 3.43% YTD;...
- [SCHD Has Lost The Juice (Rating Downgrade) (NYSEARCA:SCHD)](https://www.google.com/goto?url=CAESoAEBxCJF19W-P5mfz0P_cZwBUN4k3hVJqKcJi6B3dclc8woiuSopZWL_HaFfoUbDw1PKJf5bI8tuMZDWwhq6EHprxf0gjuSpuPn0XHNWRToZr3FCVzN5TsZlpKiPS_-29O0QjA_vOyArYWPI0wjL5fhkxFZM3zAMxq7k-Wfvp-KqrgzdbzrHciqysRdOCxTNhK8IdAzW7wnpLtlnBsBFvoSm&gsessionid=6eSgHmPaGujo4S7BU8Swnh07aWIxZl1BButpTdD7v5EWK9cYRmFU6w)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The Schwab US Dividend Equity ETF has significantly out-performed the broader market on a year-to-date basis. However, I think we've gotten to the point...
- [Biotech Stocks Face Major Drug Data and FDA Deadlines](https://www.google.com/goto?url=CAESdwHEIkXXQKZRipklN6f-ubk9qp95_6XxdcByec0JX8G27-9UJGUZ45vZy0Iaops6kt-H162wMoyzAEWMWSiiyVimYwillW-SwofsNEILWeKei27MtEGsdy--2YpauPqZdD44NKgIoJq8lq6R-KHepJGaMUwLuT8p&gsessionid=6eSgHmPaGujo4S7BU8Swnh07aWIxZl1BButpTdD7v5EWK9cYRmFU6w)  
  <sub>Demokratis.co.id, 24 hours ago</sub>  
  Biotech stocks face major clinical trial disclosures, Pfizer's 2027 financial outlook and two FDA decisions as investors monitor the pharmaceutical sector.
- [Sellas Presents SLS009 Leukemia Data as Biotech Stocks Slide](https://www.google.com/goto?url=CAESeAHEIkXXWO8Kzzp0TGwgb0A3i6l3jbVh51b99a9moA-TLCcfEq-E13g8viXV3vTofeKKxW6WMyxL_XlzRF68mjVnp3WLlOnxcVXca9L1bxd3wL6wHRb6V9hy6HSC0RplVW03ISP9ooY1VObKHwReN0MBeb9tN0iq0g&gsessionid=6eSgHmPaGujo4S7BU8Swnh07aWIxZl1BButpTdD7v5EWK9cYRmFU6w)  
  <sub>BeritaJejaring.co.id, 24 hours ago</sub>  
  Sellas prepares to present Phase 2 SLS009 results showing a 34% response rate in difficult-to-treat AML patients as biotech stocks face market pressure.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 177.24 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 181.90 (-2.6%), 50d 180.86 (-2.0%), 200d 162.86 (+8.8%); 50d above 200d
Momentum: RSI(14) 39.5 | MACD -0.576 vs signal 0.320 (histogram -0.896)
Returns: 1d -0.7% | 5d -4.2% | 1m -6.2% | 3m +5.6%
52-week range: 142.84 - 189.66 (now 73.5% of the way up)
Volatility: ATR(14) 3.08 (1.7% of price) | annualised 20d 21.4%
Volume: 0.13x the 20-day average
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
Three-year record: +12.4% a year | beta to the market 0.39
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
Weighted price target: +15.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 197.42M | fund size: 34.99B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [FDIS: Consumer Discretionary Sector Dashboard For December (NYSEARCA:FDIS)](https://seekingalpha.com/article/4977724-fdis-consumer-discretionary-sector-dashboard-for-december?source=feed_sector_etf_portfolio_strategy)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  Consumer services remain significantly undervalued against 11-year averages, with excellent quality, despite a deterioration in the value score.
- [My ETF Leader And Laggard Predictions For 2027 (NYSEARCA:SPY)](https://seekingalpha.com/article/4977617-my-etf-leader-and-laggard-predictions-for-2027)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  State Street sector ETFs: XLV, XLP and XLI could lead in 2027; up to 50 basis points of Fed hikes may pressure utilities and materials.
- [Top ETFs](https://www.google.com/goto?url=CAESaQHEIkXXLq8KtVVdp7TJjkivMrll9Rq_8fO4IVpng0C80s0TkwiDqVhEIAN8jSXZN_vu2rWcukUUvDl0tHiHbr32jlbNCY3KKyCxGNSWn0LiDhphaWFoJCO43lqKfQ-Trwrkj7Lm0Rd5yg&gsessionid=V05C5o73p0zSveilYKOgarBDLEz19zZaXO6TRdHIRwuwybDRK8FrHw)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  First Trust NASDAQ Clean Edge Smart Grid Infrastructure Index Fund. 154.31. +2.02 (+1.33%). +2.02, +1.33%, 741,499, 163.78, 177.05, -15.43%, +0.37%, -0.95%.
- [BetaPro Crude Oil Inverse Leveraged Daily Bear ETF (HOD.TO) Latest Stock News & Headlines - Yahoo Finance](https://www.google.com/goto?url=CAESagHEIkXXJxmYQPLniwhesiecEZ4rNwoY6adNZ0wWqO0UIDlM6W9mQx-i_SLmYmpRLXvCYSYPz5SPGArKL4dYZJOBUatGls-f1ZX4IrkiSLsJJwHk8l7QvKkAaQCSskQShOTdVIKNyhlgapA&gsessionid=V05C5o73p0zSveilYKOgarBDLEz19zZaXO6TRdHIRwuwybDRK8FrHw)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Get the latest BetaPro Crude Oil Inverse Leveraged Daily Bear ETF (HOD.TO) stock news and headlines to help you in your trading and investing decisions.
- [The Ultimate Guide To The Restaurant Industry In 2027](https://www.google.com/goto?url=CAESsgEBxCJF14JIoDbS9_4zo1rF6cpoYJmTA3japmOIYXBEyt3QgrdBBDeZvRteG6jQay2RiR2LU_pfniWqIEsRNp0Vm2eCL_GSKcfoIsR8WXhAqNmVaH68RRGyJuK2lYaQqi4IqSEXW6tE8wpefgLFnCIlX_3BIyoaQEn7_CUC8GgPZZKHyMSR2JSYnNBLRiE5HOqNb1iFKiRGGYjLFS9dwLL5a5SUBdcv8HyKKMWuFMxN8nrB&gsessionid=V05C5o73p0zSveilYKOgarBDLEz19zZaXO6TRdHIRwuwybDRK8FrHw)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Restaurant investing in 2027 hinges on scale and value: 4.8% projected nominal growth translates to just 1.3%-1.8% after inflation.
- [RH retreats 9% below its 52-week low, extending two-day slide (RH)](https://www.google.com/goto?url=CAESnAEBxCJF15img0V2PrW3vIX6Nx13hIVjc1sAilLtAlNwRNNaWg_6OwZgJlbZj9bgsWjzimYPYjeSCCfq-I-QAqGC_y3XnD9jqmAm4qAQiQyjQJ6HPOjpQ6kDC3_A8tadgtEo1ux3J-pFACvFSX69H823XZHD_h6VD806b5GGm1VyxC766vFWfe_UU4nsaWrd_QLiQPsRgJDQaiV9z0M&gsessionid=V05C5o73p0zSveilYKOgarBDLEz19zZaXO6TRdHIRwuwybDRK8FrHw)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  RH shares fall 9% to $58.70, below the $63.40 52-week low, after losing more than 34% over the prior five trading days.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 116.33 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 117.66 (-1.1%), 50d 116.55 (-0.2%), 200d 115.44 (+0.8%); 50d above 200d
Momentum: RSI(14) 46.9 | MACD -0.315 vs signal 0.231 (histogram -0.546)
Returns: 1d +0.8% | 5d -0.7% | 1m -3.0% | 3m +5.6%
52-week range: 105.66 - 124.52 (now 56.6% of the way up)
Volatility: ATR(14) 2.27 (2.0% of price) | annualised 20d 26.5%
Volume: 0.11x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.81 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 120.25M | fund size: 13.99B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.51 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 10.78 (-2.5%), 50d 11.34 (-7.3%), 200d 10.46 (+0.4%); 50d above 200d
Momentum: RSI(14) 38.7 | MACD -0.164 vs signal -0.156 (histogram -0.008)
Returns: 1d -1.8% | 5d -1.3% | 1m -5.7% | 3m -7.8%
52-week range: 9.02 - 12.47 (now 43.0% of the way up)
Volatility: ATR(14) 0.19 (1.9% of price) | annualised 20d 31.1%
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
Cost of holding this fund instead of sugar itself: -7.7% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -7.8%, commodity -3.0%, gap -4.8% | 6 months: fund +11.4%, commodity +26.1%, gap -14.7% | 12 months: fund +7.7%, commodity +15.4%, gap -7.7%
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
Contract: SUGAR NO. 11 - ICE FUTURES U.S. (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 12.4% of open interest (1,125,882 contracts)
Change on the week: -2.0% of open interest
Crowding: 75% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +3.5% (1.30M) over 7d | 1 month: -30.6% (-17.13M) over 31d
Shares outstanding: 3.71M | fund size: 38.94M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 16.81 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 17.15 (-2.0%), 50d 17.54 (-4.2%), 200d 18.14 (-7.3%); 50d below 200d
Momentum: RSI(14) 36.0 | MACD -0.167 vs signal -0.145 (histogram -0.022)
Returns: 1d -0.3% | 5d -2.1% | 1m -2.2% | 3m -15.8%
52-week range: 16.47 - 20.29 (now 8.8% of the way up)
Volatility: ATR(14) 0.22 (1.3% of price) | annualised 20d 16.1%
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
Cost of holding this fund instead of corn itself: -8.2% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -15.8%, commodity -16.9%, gap +1.1% | 6 months: fund -0.7%, commodity +7.3%, gap -8.0% | 12 months: fund -5.3%, commodity +2.8%, gap -8.2%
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
Contract: CORN - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 6.3% of open interest (1,804,157 contracts)
Change on the week: -1.6% of open interest
Crowding: 3% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +2.6% (3.34M) over 7d | 1 month: +26.8% (28.19M) over 31d
Shares outstanding: 7.94M | fund size: 133.51M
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 31.79 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 33.22 (-4.3%), 50d 36.68 (-13.3%), 200d 37.68 (-15.6%); 50d below 200d
Momentum: RSI(14) 31.9 | MACD -1.259 vs signal -1.284 (histogram 0.025)
Returns: 1d +1.0% | 5d -4.1% | 1m -13.0% | 3m -17.6%
52-week range: 31.47 - 41.43 (now 3.2% of the way up)
Volatility: ATR(14) 0.76 (2.4% of price) | annualised 20d 33.6%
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

```text
Cost of holding this fund instead of copper itself: -3.2% a year -- a steady drag
Measured: 3 months: fund -17.6%, commodity -17.8%, gap +0.2% | 6 months: fund -19.6%, commodity -18.5%, gap -1.1% | 12 months: fund -3.2%, commodity +0.1%, gap -3.2%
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
Contract: COPPER- #1 - COMMODITY EXCHANGE INC. (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 8.1% of open interest (288,583 contracts)
Change on the week: +1.7% of open interest
Crowding: 5% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +3.5% (15.91M) over 7d | 1 month: -15.8% (-89.26M) over 31d
Shares outstanding: 14.97M | fund size: 475.82M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 338.23 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 337.81 (+0.1%), 50d 358.21 (-5.6%), 200d 395.44 (-14.5%); 50d below 200d
Momentum: RSI(14) 44.4 | MACD -4.933 vs signal -6.373 (histogram 1.440)
Returns: 1d +0.9% | 5d -1.9% | 1m -4.8% | 3m -13.7%
52-week range: 322.87 - 495.90 (now 8.9% of the way up)
Volatility: ATR(14) 7.48 (2.2% of price) | annualised 20d 33.0%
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
Cost of holding this fund instead of gold itself: -0.1% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -13.7%, commodity -15.6%, gap +1.9% | 6 months: fund -14.9%, commodity -14.9%, gap -0.0% | 12 months: fund -14.5%, commodity -14.4%, gap -0.1%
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
Contract: GOLD - COMMODITY EXCHANGE INC. (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 28.0% of open interest (352,525 contracts)
Change on the week: +1.7% of open interest
Crowding: 65% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 260.30M | fund size: 88.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [DIREXION DAILY SILVER BULL 2X ETF (USLV) ETF Price and Holdings](https://www.businessinsider.com/markets/etfs/direxion-daily-silver-bull-2x-etf-us25461h5239)  
  <sub>Business Insider, 10 hours ago</sub>  
  Markets ETFs. DIREXION DAILY SILVER BULL 2X ETF ETF, USLV. 6.20 +0.19 (+3.16%). Updated Dec 15, 2026 12:16:36 AM ET. Latest News.
- [Gold could gain as Fed rate bets shift again, gold and silver ETFs increase despite price weakness – Heraeus](https://www.kitco.com/news/article/2026-12-14/gold-could-gain-fed-rate-bets-shift-again-gold-and-silver-etfs-increase)  
  <sub>Kitco, 23 hours ago</sub>  
  (Kitco News) – The market's expectations of significant rate hikes next year could change, which would likely be enough to boost gold prices even before...
- [Silver Rate Today 15 Dec 2026 - Live Silver Prices Per 10gm & kg](https://www.google.com/goto?url=CAESYQHEIkXXFXj97V9upWC7wLpLZNHIPQ900FyIARe-QcgytwnIMrn0wlfWNqWX6E64_t8KVFAyitIx2KkR8PnYyxIDL4cbroKrtZY3yu_zAvWFWmZw7Eo-r2W9_b1RCUj-da8&gsessionid=jT3VaV3z7q0NYCiUUEAq_rHbOoDjBCnODwvlVq5SEs9Dk_k4i8N4Pw)  
  <sub>Kotak Neo, 3 hours ago</sub>  
  Silver is an ideal investment option for people seeking an affordable entry into precious metals. To know more about their suitability, here's a quick look...
- [Silver Rate Today in Vidisha (14 Dec 2026)](https://www.google.com/goto?url=CAESfgHEIkXXz6YQUlDdrgCOoYnFvxetPkpc79ASQ8Kzvn2s6gEmmfO2IvqO7S0hpOjrM1CLay-QVt12kYnoCWJEs9zcTxqJTlB-EPAPfcqo4i0I56aZjj2sliNixQVVQeqP_DFQKNRy4tIAsrWUi9yEdVcgY3iwyFCEf8H4hsJGXQ&gsessionid=jT3VaV3z7q0NYCiUUEAq_rHbOoDjBCnODwvlVq5SEs9Dk_k4i8N4Pw)  
  <sub>Kotak Neo, 4 hours ago</sub>  
  Today's silver price in Vidisha is -/kg or -/10g. Retail rates can vary with purity, market movements, demand, GST, and dealer charges.
- [Silver Rate Today in Kolkata (15 Dec 2026)](https://www.google.com/goto?url=CAESfgHEIkXX6RQ2Q3OffmHm_RiHdiJ5whaNFAHMKChJ6UMAUWwsxSX1EeLQpyHL0oBFq-CGw142_rimSWAv7fRlbnhGKLjkqCZAZ8b6uWCMeNQSQU_igG4rN7BbM7bkIA01wH7s7UpUtoYjoGt7a9LUqP_sv_NO4V7QxsiLE5iGiQ&gsessionid=jT3VaV3z7q0NYCiUUEAq_rHbOoDjBCnODwvlVq5SEs9Dk_k4i8N4Pw)  
  <sub>Kotak Neo, 4 hours ago</sub>  
  Today's silver price in Kolkata is ₹1,81,900/kg or ₹1,819/10g. Retail rates can vary with purity, market movements, demand, GST, and dealer charges.
- [Aditya Birla Sun Life Silver ETF FOF-Regular Plan-Growth](https://www.google.com/goto?url=CAESpwEBxCJF1ykfOnHmpJhswZ7UW6Sgiov0JDpENuB6D7YYobonaUS5La952-iSPWJrNlkOTN39NLrBYUO65f_qRqM5VVbWu5oAKDhQX6gJBfCXc9sAk6adeWk3gdCZt2Uxc4VhWnMmlP-26eTxqneIBC3ySanAOytRHdQvXA03uDDr9UlGEZzCM066A299Deiyq226gPOzzNGx14oXa7tSzSHMtetstiEh3w&gsessionid=jT3VaV3z7q0NYCiUUEAq_rHbOoDjBCnODwvlVq5SEs9Dk_k4i8N4Pw)  
  <sub>Alice Blue, 12 hours ago</sub>  
  Aditya Birla Sun Life Silver ETF FOF-Regular Plan-Growth expense ratio, returns portfolio and risk level. Invest online with Alice Blue.
- [Silver Has Crashed Before. Here's How the Long Recovery Took After 1980 and 2011.](https://www.google.com/goto?url=CAESngEBxCJF19R3ukt3jZqaPUHbRvq9swpILfCuE5moC824gMzmnegwTxzooy5QMqPsxInJdTD8kmEyaH7gEU9yzF8tamJcr08xZOkQvuma4b3FSIS-89TIAPtoEoY-3TkNQT7NFjfjbn6h03Z2A8PIk1HDRpghJou2FglS_Kgs_5zYq5PVx9LocXsywrsHwOC46cE1ipGrHb3fEid7UcGT4Q&gsessionid=jT3VaV3z7q0NYCiUUEAq_rHbOoDjBCnODwvlVq5SEs9Dk_k4i8N4Pw)  
  <sub>Nasdaq, 18 hours ago</sub>  
  Rising interest rates are driving investors away from silver. Tighter regulations for data centers and other macro headwinds for its industrial customers...
- [Gold price extends retreat on strong dollar, outlook for more Fed rate hikes (GLD:NYSEARCA)](https://www.google.com/goto?url=CAES1gEBxCJF15wUekDzduSkauBJp70ZKLS72zK0WH2xP2kBOziPgySNlHThPR7wvzcpPmOlLU7w0ufq4rCo3FPiC0NrdC-DeyYcSkbQHYu28VezJAPxU6l1GJXdbPH5ti8L7zDG-9K0AvKMHbfnwd0bJSQ36tvzgmhOcYvXufUGJYEyFIkeTiAjnGAayGmWdq85-D5oJH4RCk87gXwVN78121ZAol32vUlluHxBtlogN4AwcO2OvpgCjZUYLfbjh9f8uzNILsptEAp9v7qtv5o08_NF30SqyzOv&gsessionid=jT3VaV3z7q0NYCiUUEAq_rHbOoDjBCnODwvlVq5SEs9Dk_k4i8N4Pw)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Gold and silver futures fell for the third straight session since the US Federal Reserve raised rates and signaled further increases next year.
- [SIP Investments Decline in October 2026: SIP Stoppage Ratio Rises to 116%, AMFI Report Reveals](https://www.google.com/goto?url=CAESewHEIkXXu0aKOEZaCDzr4RvEEi0IS3h1jRR0x-5Gc0b5-BMjamnmoaNLcKR81UilZv2m4Ek3VrU3Ikylhl0XSd9U2v-m2VtEMN1aiK0hFjHBEdSv9JZ7T603xppNCwMUPynF1mhEdgyGGir96WQw-jv0WXLGpPgrY73C7Q&gsessionid=jT3VaV3z7q0NYCiUUEAq_rHbOoDjBCnODwvlVq5SEs9Dk_k4i8N4Pw)  
  <sub>LiveChennai, 21 hours ago</sub>  
  India`s mutual fund industry has witnessed a slight decline in Systematic Investment Plan (SIP) contributions in October 2026, according to the latest data...
- [Silver price forecast: White metal tanks 42% in 2026 YTD, worst annual fall since 1981; can silver rate recover in 2027?](https://www.google.com/goto?url=CAES7wEBxCJF18A_8u_leFThkNai2cYb8_Zd0gLsuCeMQ5GuQjiggCd7mJxvw1PozY50lGaQHmTNBpzsGMO8tGa09h8Tm2hRJ1SfzRElPlpuFldMTMG-SeD3aqJ-rTnzCqypUjrdoskINr9iJJSa-9JpTFyzy_O921PXhmyuEwcjrWNIMiXcPE_91ZkSHm9HOpB9AICdnSJksQXShn9l8_w64k0pDvjah3teljFSvT2c9UBfxs7UbgySo43L-Sq61N-9yewSZ7lFIkuAg6EEERO1y4JtToSidDGquU9uDdOhhexi7ju94agYNi_isTK5gmK9pw&gsessionid=jT3VaV3z7q0NYCiUUEAq_rHbOoDjBCnODwvlVq5SEs9Dk_k4i8N4Pw)  
  <sub>Livemint, 6 hours ago</sub>  
  Silver has plunged about 65% from its January 2026 record, with prices near $42.58 an ounce and domestic futures down 64.67% from their peak.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.72 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 39.63 (-2.3%), 50d 45.37 (-14.7%), 200d 58.22 (-33.5%); 50d below 200d
Momentum: RSI(14) 40.4 | MACD -1.677 vs signal -1.930 (histogram 0.253)
Returns: 1d +2.6% | 5d -4.9% | 1m -12.3% | 3m -32.1%
52-week range: 36.84 - 105.60 (now 2.7% of the way up)
Volatility: ATR(14) 1.70 (4.4% of price) | annualised 20d 62.2%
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
Cost of holding this fund instead of silver itself: -0.8% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -32.1%, commodity -33.3%, gap +1.2% | 6 months: fund -38.9%, commodity -38.7%, gap -0.2% | 12 months: fund -31.0%, commodity -30.2%, gap -0.8%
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
Contract: SILVER - COMMODITY EXCHANGE INC. (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 3.0% of open interest (114,547 contracts)
Change on the week: -1.9% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 341.45M | fund size: 13.22B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.00 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 26.14 (-0.5%), 50d 26.31 (-1.2%), 200d 25.59 (+1.6%); 50d above 200d
Momentum: RSI(14) 45.3 | MACD 0.026 vs signal 0.022 (histogram 0.004)
Returns: 1d -0.5% | 5d -1.1% | 1m +0.1% | 3m -7.0%
52-week range: 21.71 - 28.14 (now 66.8% of the way up)
Volatility: ATR(14) 0.26 (1.0% of price) | annualised 20d 12.9%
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
Cost of holding this fund instead of soybeans itself: 0.2% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -7.0%, commodity -6.0%, gap -1.0% | 6 months: fund +6.8%, commodity +9.8%, gap -3.0% | 12 months: fund +15.5%, commodity +15.3%, gap +0.2%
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
Contract: SOYBEANS - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 13.4% of open interest (998,929 contracts)
Change on the week: -1.2% of open interest
Crowding: 37% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.5% (-197.09K) over 7d | 1 month: -6.9% (-2.74M) over 31d
Shares outstanding: 1.42M | fund size: 36.96M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Analysts skeptical as Trump seeks deal to ship U.S. crude oil to China for refining (USO:NYSEARCA)](https://seekingalpha.com/news/4682393-analysts-skeptical-as-trump-seeks-deal-to-ship-us-crude-oil-to-china-for-refining)  
  <sub>Seeking Alpha, 14 hours ago</sub>  
  President Trump said he is working on a deal to send US crude oil to China for refining, a move that would mark the first such shipment in nearly two years;...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 11.03 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 10.31 (+7.0%), 50d 10.19 (+8.3%), 200d 10.79 (+2.3%); 50d below 200d
Momentum: RSI(14) 59.4 | MACD 0.244 vs signal 0.115 (histogram 0.130)
Returns: 1d +0.3% | 5d +9.3% | 1m +8.7% | 3m +6.5%
52-week range: 9.00 - 16.90 (now 25.8% of the way up)
Volatility: ATR(14) 0.44 (4.0% of price) | annualised 20d 62.5%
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
Cost of holding this fund instead of natural gas itself: -8.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund +6.5%, commodity +35.3%, gap -28.8% | 6 months: fund -6.2%, commodity +20.7%, gap -26.9% | 12 months: fund -13.3%, commodity -4.9%, gap -8.4%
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
Contract: NAT GAS NYME - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 16.5% of open interest (1,563,022 contracts)
Change on the week: -0.8% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 12.08M | fund size: 133.35M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Analysts skeptical as Trump seeks deal to ship U.S. crude oil to China for refining (USO:NYSEARCA)](https://seekingalpha.com/news/4682393-analysts-skeptical-as-trump-seeks-deal-to-ship-us-crude-oil-to-china-for-refining)  
  <sub>Seeking Alpha, 14 hours ago</sub>  
  President Trump said he is working on a deal to send US crude oil to China for refining, a move that would mark the first such shipment in nearly two years;...
- [‘Iran Depends on Access to Global Markets Far More’: Bessent Mocks Tehran as Strait of Hormuz Tensions Fl](https://www.benzinga.com/news/politics/26/12/64150361/iran-depends-on-access-to-global-markets-far-more-bessent-mocks-tehran-as-strait-of-hormuz-tensions-flare-touts-oil-production-recovery-in-middle-east)  
  <sub>Benzinga, 6 hours ago</sub>  
  Bessent says Gulf oil output has recovered, limiting Iran's leverage, while new Strait of Hormuz tensions raise energy market concerns.
- [USO Jan 2027 145.500 put (USO270122P00145500) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAESfQHEIkXXZxxLV1CFIiWfOaWJIheQYi59ASw8QfP4TXhhBTjUK3_xhlIB_muRZV2ZA_ntJTWxxBRJ0r0eUnZnM0ifCXVEfoWe37ZD1z8WRSX4F22evCcroFxevioan8lrpY3bfgvOBfd1iemAJayJJq0jI23YzdppNWxvOrQo&gsessionid=NwEetUsng_K_Jl83HfVXMvt9kP3Uls52jev8LIUuvuPPH8fBQsnlxA)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  USO Jan 2027 145.500 put (USO270122P00145500) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Saudi says crude production tumbled 12% in November amid escalating attacks (CL1:COM:Commodity)](https://www.google.com/goto?url=CAESqwEBxCJF17BwyG-iheqHtNIzC0CUQef08VJiZah7EraMMdYng38z4eJ5k8Fo-xInoGYpgX3sH9KWwwxWqi-QJwvfp1Uv8U72wLvbMJTIOF2SjdOi1qCxLDo_OVYEgr6EwtCBbFs3Z-KHzfKwN3xFX-WemvWHXR8QQcUjC_9IJO_Zmc5XHP_2plgwG2xWxA8be8s7V2JML8LIFJvUslNLQInMv-lQhlLtcFZ0NyE&gsessionid=NwEetUsng_K_Jl83HfVXMvt9kP3Uls52jev8LIUuvuPPH8fBQsnlxA)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  Saudi Arabia said its crude production fell 12% last month from the wartime peak reached in October, as escalating attacks on shipping and Houthi strikes...
- [USO Jan 2027 126.000 call (USO270122C00126000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXzPZTT8hA07Wtnk9HtSVr-Osd8qI7dGZv60RhlNlW_Jvqjq-yVsgMJUaz-W09JTUszZI-ly-Yc7vlaCA_NLm8k_6H03ddLQq5TJl-LaZA9rLtfwlfIWgpT3kvtq9afLCURdKh_CS9tx86udzIccf8zSNK&gsessionid=NwEetUsng_K_Jl83HfVXMvt9kP3Uls52jev8LIUuvuPPH8fBQsnlxA)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Interactive Chart for USO Jan 2027 126.000 call (USO270122C00126000), analyze all the data with a huge range of indicators.
- [Equity Volatility Calm As Investors Monetize Hedges](https://www.google.com/goto?url=CAESlAEBxCJF15qkxaK6dHDVDigwREaix0AOUrFwNIqzfk10f6ziXp7nz1eq1aAdKeBlXPPFSH-RZ354eEYX6-q3YVZZFfFwHxN57MRAyXIpwvbfliILDq9jasItEPCl64tnNsRwJno2FalnPoHp-qvlxvtJMJX1wcbI1wUjzufGnU2joGH97sIYtL5-TV586v1fE8YODhyM&gsessionid=NwEetUsng_K_Jl83HfVXMvt9kP3Uls52jev8LIUuvuPPH8fBQsnlxA)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Implied volatilities were mixed last week as the Fed raised rates and guided toward 2-3 additional hikes next year.
- [USO Jan 2027 139.000 put (USO270122P00139000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXeNV2lTDPjXgzuEblPv3h_jNTaWykm-4q1Mf7faO4ZSVsnmVkQe0x-P5rH33kX4ONEq5duX9AV12Iv-yLkXV0WpXvGC5w3Um51dILIbFdtnUqMCF6xiRQe3_PmIhkMZrs3r3pMyAeOhgPs3UtWH_nXv_c&gsessionid=NwEetUsng_K_Jl83HfVXMvt9kP3Uls52jev8LIUuvuPPH8fBQsnlxA)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  Interactive Chart for USO Jan 2027 139.000 put (USO270122P00139000), analyze all the data with a huge range of indicators.
- [Oracle Earnings: Will ORCL Stock Pop Or Drop? The Probabilities](https://www.google.com/goto?url=CAESqAEBxCJF135QmSzGRqNLeTdQS4PUjRFv23wus8FPSiNEMg86kQ_ArYTb3mFANwLfOj-XsNhEosyDUmRFD658JiEFImzhsEfWVrk-731Rvz4INwPTgDQjC1eSFIZhtvL36x-H_o6pzwBNl6n3kIMpavAQAFom3DtH4mrH9fYhlKSA-CFjytsMrzMS_z_PZlW18ugTfn_8iNgRGx7C3gYfxGOK5dVi57QD5s8&gsessionid=NwEetUsng_K_Jl83HfVXMvt9kP3Uls52jev8LIUuvuPPH8fBQsnlxA)  
  <sub>Benzinga, 18 hours ago</sub>  
  Bond Market Sends A Different Message Than The Fed Please click here for a chart of Nasdaq 100 ETF (QQQ). Note the following: The chart shows QQQ is below...
- [USO Jan 2027 180.000 call (USO270122C00180000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXqzo7QyYijGm4sok4N8ZgtpSGWqsKTZiFjswN8gcWDSH-u3Q9bU6FizU0ZmggZybaakCMRqGQx-f5gx21jt6U8vTZT-wRvDbmcMJ9cUM_aqqiW0zLTtGNvynBmwjqAWmg0PYA4PwFonoDBLQ6&gsessionid=NwEetUsng_K_Jl83HfVXMvt9kP3Uls52jev8LIUuvuPPH8fBQsnlxA)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Find the latest USO Jan 2027 180.000 call (USO270122C00180000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 128.77 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 136.96 (-6.0%), 50d 147.24 (-12.5%), 200d 133.76 (-3.7%); 50d above 200d
Momentum: RSI(14) 34.9 | MACD -4.222 vs signal -3.599 (histogram -0.623)
Returns: 1d -0.6% | 5d -6.1% | 1m -11.5% | 3m -17.5%
52-week range: 66.17 - 169.53 (now 60.6% of the way up)
Volatility: ATR(14) 4.30 (3.3% of price) | annualised 20d 39.6%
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
US inventories, week ending 2026-12-04 (published the following Wednesday)
  Crude oil: 424.6 million barrels, +2.4 on the week (a build), 56% percentile over 52 weeks
  Petrol: 223.2 million barrels, +4.4 on the week (a build), 63% percentile over 52 weeks
  Diesel: 112.7 million barrels, +5.9 on the week (a build), 67% percentile over 52 weeks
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
Contract: WTI-PHYSICAL - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 0.3% of open interest (1,859,819 contracts)
Change on the week: -1.0% of open interest
Crowding: 12% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 35d
Shares outstanding: 119.10M | fund size: 15.34B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.71% (-0.13 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.26% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 105.92 (+1.18 on the week)
Volatility (VIX): 23.48 (+1.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.14 (bar of 2026-12-15), from 501 daily bars
Trend: vs 20d SMA 21.16 (-4.8%), 50d 22.24 (-9.5%), 200d 23.60 (-14.6%); 50d below 200d
Momentum: RSI(14) 25.4 | MACD -0.528 vs signal -0.476 (histogram -0.052)
Returns: 1d -0.6% | 5d -4.5% | 1m -7.9% | 3m -24.1%
52-week range: 19.88 - 28.00 (now 3.2% of the way up)
Volatility: ATR(14) 0.35 (1.7% of price) | annualised 20d 19.2%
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
Cost of holding this fund instead of wheat itself: -5.5% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -24.1%, commodity -24.3%, gap +0.1% | 6 months: fund -11.5%, commodity -7.1%, gap -4.3% | 12 months: fund -1.9%, commodity +3.6%, gap -5.5%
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
Contract: WHEAT-SRW - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 15.0% of open interest (512,442 contracts)
Change on the week: +2.4% of open interest
Crowding: 32% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +2.9% (5.83M) over 7d | 1 month: -6.0% (-13.03M) over 31d
Shares outstanding: 10.21M | fund size: 205.61M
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

