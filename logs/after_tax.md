# After Israeli tax and in shekels

Record through 2026-12-16, written 2026-12-17T02:56:51.152381+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-16; 67 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `b0b68f483fa04cf86aec1977a9299bad1d2fc12c185c9075b17afcb8e7a8f5c1`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $97,977 (−2.02%) | $97,971 (−2.03%) | $97,977 (−2.02%) | ₪328,811 (+8.77%) | ₪328,791 (+8.76%) | ₪328,811 (+8.77%) | +10.79 points | +10.79 points | ₪0 | ₪20 |
| Model fund | $91,749 (−8.25%) | $91,724 (−8.28%) | $91,724 (−8.28%) | ₪310,019 (+0.92%) | ₪309,935 (+0.89%) | ₪309,935 (+0.89%) | +9.17 points | +9.17 points | ₪84 | ₪84 |
| Momentum fund | $95,994 (−4.01%) | $95,989 (−4.01%) | $95,989 (−4.01%) | ₪324,365 (+5.59%) | ₪324,345 (+5.58%) | ₪324,345 (+5.58%) | +9.59 points | +9.59 points | ₪19 | ₪19 |
| Hybrid fund | $97,094 (−2.91%) | $96,864 (−3.14%) | $97,087 (−2.91%) | ₪328,082 (+6.80%) | ₪327,305 (+6.54%) | ₪328,057 (+6.79%) | +9.70 points | +9.68 points | ₪25 | ₪776 |
| VT fund | $90,710 (−9.29%) | $90,710 (−9.29%) | $90,710 (−9.29%) | ₪306,511 (−0.22%) | ₪306,511 (−0.22%) | ₪306,511 (−0.22%) | +9.07 points | +9.07 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
