# After Israeli tax and in shekels

Record through 2026-12-28, written 2026-12-29T04:31:45.703638+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-28; 74 day(s) from the Bank of Israel, 4 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb), 2026-12-25 (carried). Table SHA-256 `6fc57400678dc2a0b8ef6181978cf3c7ae0b998773db6fcf2a2ceb148f3ebf7c`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,408 (−1.59%) | $98,346 (−1.65%) | $98,408 (−1.59%) | ₪325,631 (+7.72%) | ₪325,426 (+7.65%) | ₪325,631 (+7.72%) | +9.31 points | +9.30 points | ₪0 | ₪205 |
| Model fund | $91,346 (−8.65%) | $91,321 (−8.68%) | $91,321 (−8.68%) | ₪303,909 (−1.07%) | ₪303,827 (−1.10%) | ₪303,827 (−1.10%) | +7.58 points | +7.58 points | ₪82 | ₪82 |
| Momentum fund | $94,998 (−5.00%) | $94,993 (−5.01%) | $94,993 (−5.01%) | ₪316,059 (+2.88%) | ₪316,040 (+2.88%) | ₪316,040 (+2.88%) | +7.89 points | +7.89 points | ₪19 | ₪19 |
| Hybrid fund | $95,458 (−4.54%) | $95,349 (−4.65%) | $95,451 (−4.55%) | ₪317,588 (+3.38%) | ₪317,225 (+3.26%) | ₪317,564 (+3.37%) | +7.92 points | +7.91 points | ₪24 | ₪363 |
| VT fund | $94,705 (−5.30%) | $94,705 (−5.30%) | $94,705 (−5.30%) | ₪315,082 (+2.57%) | ₪315,082 (+2.57%) | ₪315,082 (+2.57%) | +7.86 points | +7.86 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
