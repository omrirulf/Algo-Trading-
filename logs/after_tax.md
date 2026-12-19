# After Israeli tax and in shekels

Record through 2026-12-18, written 2026-12-19T01:49:38.545327+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-18; 69 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `b0449459028d4c9644ed90be780fe596361a8c7eeeeb5e691a281ef86fd1c22f`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,195 (−1.81%) | $98,173 (−1.83%) | $98,195 (−1.81%) | ₪330,230 (+9.24%) | ₪330,155 (+9.21%) | ₪330,230 (+9.24%) | +11.04 points | +11.04 points | ₪0 | ₪74 |
| Model fund | $91,288 (−8.71%) | $91,263 (−8.74%) | $91,263 (−8.74%) | ₪307,002 (−0.06%) | ₪306,919 (−0.09%) | ₪306,919 (−0.09%) | +8.65 points | +8.65 points | ₪83 | ₪83 |
| Momentum fund | $94,669 (−5.33%) | $94,664 (−5.34%) | $94,664 (−5.34%) | ₪318,373 (+3.64%) | ₪318,354 (+3.63%) | ₪318,354 (+3.63%) | +8.97 points | +8.97 points | ₪19 | ₪19 |
| Hybrid fund | $95,682 (−4.32%) | $95,672 (−4.33%) | $95,675 (−4.33%) | ₪321,779 (+4.75%) | ₪321,744 (+4.73%) | ₪321,754 (+4.74%) | +9.06 points | +9.06 points | ₪25 | ₪35 |
| VT fund | $93,164 (−6.84%) | $93,164 (−6.84%) | $93,164 (−6.84%) | ₪313,309 (+1.99%) | ₪313,309 (+1.99%) | ₪313,309 (+1.99%) | +8.83 points | +8.83 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
