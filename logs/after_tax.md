# After Israeli tax and in shekels

Record through 2026-12-08, written 2026-12-09T07:17:29.899256+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-08; 61 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `3642bb38e840796f210fb3b77903ea9168242debf335437bdb01178f6b5810af`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,607 (−1.39%) | $98,557 (−1.44%) | $98,607 (−1.39%) | ₪324,318 (+7.28%) | ₪324,153 (+7.23%) | ₪324,318 (+7.28%) | +8.68 points | +8.67 points | ₪0 | ₪165 |
| Model fund | $93,551 (−6.45%) | $93,528 (−6.47%) | $93,528 (−6.47%) | ₪305,817 (−0.45%) | ₪305,744 (−0.47%) | ₪305,744 (−0.47%) | +6.00 points | +6.00 points | ₪73 | ₪73 |
| Momentum fund | $94,600 (−5.40%) | $94,594 (−5.41%) | $94,594 (−5.41%) | ₪309,247 (+0.67%) | ₪309,228 (+0.66%) | ₪309,228 (+0.66%) | +6.07 points | +6.07 points | ₪18 | ₪18 |
| Hybrid fund | $95,170 (−4.83%) | $95,039 (−4.96%) | $95,162 (−4.84%) | ₪311,109 (+1.27%) | ₪310,684 (+1.13%) | ₪311,086 (+1.26%) | +6.10 points | +6.09 points | ₪24 | ₪426 |
| VT fund | $94,484 (−5.52%) | $94,484 (−5.52%) | $94,484 (−5.52%) | ₪308,870 (+0.54%) | ₪308,870 (+0.54%) | ₪308,870 (+0.54%) | +6.06 points | +6.06 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
