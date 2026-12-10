# After Israeli tax and in shekels

Record through 2026-12-09, written 2026-12-10T10:56:43.738826+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-09; 62 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `d9e2c11d1a6347ee39fb9ea84af854a1783d18bfef4b4811911cb7a18352f28e`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,500 (−1.50%) | $98,500 (−1.50%) | $98,500 (−1.50%) | ₪321,995 (+6.52%) | ₪321,995 (+6.52%) | ₪321,995 (+6.52%) | +8.02 points | +8.02 points | ₪0 | ₪0 |
| Model fund | $93,490 (−6.51%) | $93,468 (−6.53%) | $93,468 (−6.53%) | ₪307,302 (+0.03%) | ₪307,228 (+0.01%) | ₪307,228 (+0.01%) | +6.54 points | +6.54 points | ₪74 | ₪74 |
| Momentum fund | $94,195 (−5.81%) | $94,189 (−5.81%) | $94,189 (−5.81%) | ₪309,618 (+0.79%) | ₪309,599 (+0.78%) | ₪309,599 (+0.78%) | +6.59 points | +6.59 points | ₪19 | ₪19 |
| Hybrid fund | $94,877 (−5.12%) | $94,822 (−5.18%) | $94,870 (−5.13%) | ₪311,862 (+1.52%) | ₪311,680 (+1.46%) | ₪311,838 (+1.51%) | +6.64 points | +6.64 points | ₪24 | ₪182 |
| VT fund | $94,711 (−5.29%) | $94,711 (−5.29%) | $94,711 (−5.29%) | ₪311,315 (+1.34%) | ₪311,315 (+1.34%) | ₪311,315 (+1.34%) | +6.63 points | +6.63 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
