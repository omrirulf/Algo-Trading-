# After Israeli tax and in shekels

Record through 2026-12-22, written 2026-12-23T03:03:38.373287+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-22; 71 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `f14e2ce640742f446bc5572470bdd14a443917251a853669f14e759f3430f495`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,501 (−1.50%) | $98,407 (−1.59%) | $98,501 (−1.50%) | ₪327,712 (+8.41%) | ₪327,401 (+8.30%) | ₪327,712 (+8.41%) | +9.91 points | +9.90 points | ₪0 | ₪312 |
| Model fund | $91,266 (−8.73%) | $91,241 (−8.76%) | $91,241 (−8.76%) | ₪303,643 (−1.16%) | ₪303,560 (−1.18%) | ₪303,560 (−1.18%) | +7.58 points | +7.57 points | ₪82 | ₪82 |
| Momentum fund | $94,778 (−5.22%) | $94,772 (−5.23%) | $94,772 (−5.23%) | ₪315,325 (+2.64%) | ₪315,306 (+2.64%) | ₪315,306 (+2.64%) | +7.87 points | +7.87 points | ₪19 | ₪19 |
| Hybrid fund | $95,430 (−4.57%) | $95,348 (−4.65%) | $95,423 (−4.58%) | ₪317,497 (+3.35%) | ₪317,222 (+3.26%) | ₪317,472 (+3.34%) | +7.92 points | +7.91 points | ₪24 | ₪275 |
| VT fund | $93,956 (−6.04%) | $93,956 (−6.04%) | $93,956 (−6.04%) | ₪312,592 (+1.76%) | ₪312,592 (+1.76%) | ₪312,592 (+1.76%) | +7.80 points | +7.80 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
