# After Israeli tax and in shekels

Record through 2026-12-29, written 2026-12-30T03:09:23.832226+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-29; 75 day(s) from the Bank of Israel, 4 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb), 2026-12-25 (carried). Table SHA-256 `bf606a38ed2400029f2a3456c56da3108849bb7b9867c02c207d3b9a1f41c52a`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,434 (−1.57%) | $98,357 (−1.64%) | $98,434 (−1.57%) | ₪327,490 (+8.33%) | ₪327,234 (+8.25%) | ₪327,490 (+8.33%) | +9.90 points | +9.89 points | ₪0 | ₪255 |
| Model fund | $91,344 (−8.66%) | $91,319 (−8.68%) | $91,319 (−8.68%) | ₪303,354 (−1.25%) | ₪303,272 (−1.28%) | ₪303,272 (−1.28%) | +7.40 points | +7.40 points | ₪82 | ₪82 |
| Momentum fund | $95,098 (−4.90%) | $95,093 (−4.91%) | $95,093 (−4.91%) | ₪315,821 (+2.81%) | ₪315,803 (+2.80%) | ₪315,803 (+2.80%) | +7.71 points | +7.71 points | ₪19 | ₪19 |
| Hybrid fund | $95,531 (−4.47%) | $95,400 (−4.60%) | $95,523 (−4.48%) | ₪317,257 (+3.27%) | ₪316,822 (+3.13%) | ₪317,233 (+3.27%) | +7.74 points | +7.73 points | ₪24 | ₪435 |
| VT fund | $94,434 (−5.57%) | $94,434 (−5.57%) | $94,434 (−5.57%) | ₪313,616 (+2.09%) | ₪313,616 (+2.09%) | ₪313,616 (+2.09%) | +7.65 points | +7.65 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
