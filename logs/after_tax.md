# After Israeli tax and in shekels

Record through 2026-12-24, written 2026-12-25T02:53:25.310557+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-24; 73 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `cedeb8c62081a59a2a2b1025c34553127d97b88db4703f5f77fbdd0de1b56f6e`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,408 (−1.59%) | $98,346 (−1.65%) | $98,408 (−1.59%) | ₪325,534 (+7.69%) | ₪325,330 (+7.62%) | ₪325,534 (+7.69%) | +9.28 points | +9.27 points | ₪0 | ₪204 |
| Model fund | $91,325 (−8.68%) | $91,300 (−8.70%) | $91,300 (−8.70%) | ₪302,193 (−1.63%) | ₪302,111 (−1.66%) | ₪302,111 (−1.66%) | +7.05 points | +7.04 points | ₪82 | ₪82 |
| Momentum fund | $94,791 (−5.21%) | $94,786 (−5.21%) | $94,786 (−5.21%) | ₪313,665 (+2.10%) | ₪313,646 (+2.10%) | ₪313,646 (+2.10%) | +7.31 points | +7.31 points | ₪19 | ₪19 |
| Hybrid fund | $95,255 (−4.74%) | $95,161 (−4.84%) | $95,248 (−4.75%) | ₪315,199 (+2.60%) | ₪314,887 (+2.50%) | ₪315,175 (+2.60%) | +7.35 points | +7.34 points | ₪24 | ₪312 |
| VT fund | $94,975 (−5.02%) | $94,975 (−5.02%) | $94,975 (−5.02%) | ₪314,273 (+2.30%) | ₪314,273 (+2.30%) | ₪314,273 (+2.30%) | +7.33 points | +7.33 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
