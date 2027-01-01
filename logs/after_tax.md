# After Israeli tax and in shekels

Record through 2026-12-31, written 2027-01-01T03:23:23.381674+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-31; 77 day(s) from the Bank of Israel, 4 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb), 2026-12-25 (carried). Table SHA-256 `8822cd771d590345a557c8317617a2854b668d07c6d16d3f05d695c57562389f`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,167 (−1.83%) | $98,150 (−1.85%) | $98,167 (−1.83%) | ₪325,817 (+7.78%) | ₪325,759 (+7.76%) | ₪325,817 (+7.78%) | +9.61 points | +9.61 points | ₪0 | ₪58 |
| Model fund | $91,372 (−8.63%) | $91,347 (−8.65%) | $91,347 (−8.65%) | ₪307,375 (+0.06%) | ₪307,292 (+0.03%) | ₪307,292 (+0.03%) | +8.69 points | +8.68 points | ₪83 | ₪83 |
| Momentum fund | $95,145 (−4.85%) | $95,139 (−4.86%) | $95,139 (−4.86%) | ₪320,068 (+4.19%) | ₪320,049 (+4.18%) | ₪320,049 (+4.18%) | +9.04 points | +9.04 points | ₪19 | ₪19 |
| Hybrid fund | $95,628 (−4.37%) | $95,578 (−4.42%) | $95,620 (−4.38%) | ₪321,692 (+4.72%) | ₪321,526 (+4.66%) | ₪321,667 (+4.71%) | +9.09 points | +9.08 points | ₪25 | ₪166 |
| VT fund | $93,252 (−6.75%) | $93,252 (−6.75%) | $93,252 (−6.75%) | ₪313,698 (+2.12%) | ₪313,698 (+2.12%) | ₪313,698 (+2.12%) | +8.86 points | +8.86 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
