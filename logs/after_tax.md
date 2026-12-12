# After Israeli tax and in shekels

Record through 2026-12-11, written 2026-12-12T12:03:36.847323+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-11; 64 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `172ab6dee9ac75f295bdb28bc06e718b8526d8a7f58a8983cf484639e725624b`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,042 (−1.96%) | $98,042 (−1.96%) | $98,042 (−1.96%) | ₪326,087 (+7.87%) | ₪326,087 (+7.87%) | ₪326,087 (+7.87%) | +9.83 points | +9.83 points | ₪0 | ₪0 |
| Model fund | $92,133 (−7.87%) | $92,110 (−7.89%) | $92,110 (−7.89%) | ₪306,433 (−0.25%) | ₪306,358 (−0.27%) | ₪306,358 (−0.27%) | +7.62 points | +7.62 points | ₪75 | ₪75 |
| Momentum fund | $95,268 (−4.73%) | $95,262 (−4.74%) | $95,262 (−4.74%) | ₪316,860 (+3.14%) | ₪316,841 (+3.14%) | ₪316,841 (+3.14%) | +7.88 points | +7.88 points | ₪19 | ₪19 |
| Hybrid fund | $96,040 (−3.96%) | $95,847 (−4.15%) | $96,033 (−3.97%) | ₪319,430 (+3.98%) | ₪318,787 (+3.77%) | ₪319,406 (+3.97%) | +7.94 points | +7.92 points | ₪24 | ₪644 |
| VT fund | $91,950 (−8.05%) | $91,950 (−8.05%) | $91,950 (−8.05%) | ₪305,824 (−0.45%) | ₪305,824 (−0.45%) | ₪305,824 (−0.45%) | +7.60 points | +7.60 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
