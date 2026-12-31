# After Israeli tax and in shekels

Record through 2026-12-30, written 2026-12-31T03:12:23.825669+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-30; 76 day(s) from the Bank of Israel, 4 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb), 2026-12-25 (carried). Table SHA-256 `6d812e74bf9f6202e5b153274db32f31c35a74ec96c3a2be713121f987de039c`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,326 (−1.67%) | $98,279 (−1.72%) | $98,326 (−1.67%) | ₪326,539 (+8.02%) | ₪326,383 (+7.97%) | ₪326,539 (+8.02%) | +9.69 points | +9.69 points | ₪0 | ₪156 |
| Model fund | $91,369 (−8.63%) | $91,345 (−8.66%) | $91,345 (−8.66%) | ₪303,255 (−1.28%) | ₪303,172 (−1.31%) | ₪303,172 (−1.31%) | +7.35 points | +7.34 points | ₪82 | ₪82 |
| Momentum fund | $95,229 (−4.77%) | $95,224 (−4.78%) | $95,224 (−4.78%) | ₪316,066 (+2.89%) | ₪316,048 (+2.88%) | ₪316,048 (+2.88%) | +7.66 points | +7.66 points | ₪19 | ₪19 |
| Hybrid fund | $95,684 (−4.32%) | $95,515 (−4.49%) | $95,677 (−4.32%) | ₪317,577 (+3.38%) | ₪317,013 (+3.19%) | ₪317,552 (+3.37%) | +7.69 points | +7.68 points | ₪24 | ₪564 |
| VT fund | $93,755 (−6.25%) | $93,755 (−6.25%) | $93,755 (−6.25%) | ₪311,172 (+1.29%) | ₪311,172 (+1.29%) | ₪311,172 (+1.29%) | +7.54 points | +7.54 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
