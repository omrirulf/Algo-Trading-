# After Israeli tax and in shekels

Record through 2026-12-07, written 2026-12-08T07:59:06.351935+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-07; 60 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `32f54a961b65dac61dba053d66931dc3df4aa36a16c04a1d6918b049d35ce9de`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,850 (−1.15%) | $98,746 (−1.25%) | $98,850 (−1.15%) | ₪325,317 (+7.61%) | ₪324,971 (+7.50%) | ₪325,317 (+7.61%) | +8.76 points | +8.75 points | ₪0 | ₪345 |
| Model fund | $93,587 (−6.41%) | $93,564 (−6.44%) | $93,564 (−6.44%) | ₪307,806 (+0.20%) | ₪307,732 (+0.17%) | ₪307,732 (+0.17%) | +6.61 points | +6.61 points | ₪74 | ₪74 |
| Momentum fund | $94,679 (−5.32%) | $94,674 (−5.33%) | $94,674 (−5.33%) | ₪311,400 (+1.37%) | ₪311,382 (+1.36%) | ₪311,382 (+1.36%) | +6.69 points | +6.69 points | ₪19 | ₪19 |
| Hybrid fund | $95,066 (−4.93%) | $94,981 (−5.02%) | $95,059 (−4.94%) | ₪312,673 (+1.78%) | ₪312,391 (+1.69%) | ₪312,649 (+1.77%) | +6.72 points | +6.71 points | ₪24 | ₪281 |
| VT fund | $94,132 (−5.87%) | $94,132 (−5.87%) | $94,132 (−5.87%) | ₪309,601 (+0.78%) | ₪309,601 (+0.78%) | ₪309,601 (+0.78%) | +6.65 points | +6.65 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
