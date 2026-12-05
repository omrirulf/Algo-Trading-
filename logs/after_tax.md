# After Israeli tax and in shekels

Record through 2026-12-04, written 2026-12-05T03:58:04.667767+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-04; 59 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `fa6600d6b5af486b7684bdefade83cf9fa36031b78c66c05d88236ae07d46e62`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $98,760 (−1.24%) | $98,718 (−1.28%) | $98,760 (−1.24%) | ₪322,945 (+6.83%) | ₪322,808 (+6.78%) | ₪322,945 (+6.83%) | +8.07 points | +8.07 points | ₪0 | ₪137 |
| Model fund | $93,983 (−6.02%) | $93,960 (−6.04%) | $93,960 (−6.04%) | ₪309,297 (+0.68%) | ₪309,223 (+0.66%) | ₪309,223 (+0.66%) | +6.70 points | +6.70 points | ₪74 | ₪74 |
| Momentum fund | $94,391 (−5.61%) | $94,385 (−5.61%) | $94,385 (−5.61%) | ₪310,641 (+1.12%) | ₪310,622 (+1.11%) | ₪310,622 (+1.11%) | +6.73 points | +6.73 points | ₪19 | ₪19 |
| Hybrid fund | $94,834 (−5.17%) | $94,781 (−5.22%) | $94,827 (−5.17%) | ₪312,099 (+1.59%) | ₪311,925 (+1.54%) | ₪312,075 (+1.59%) | +6.76 points | +6.76 points | ₪24 | ₪173 |
| VT fund | $94,937 (−5.06%) | $94,937 (−5.06%) | $94,937 (−5.06%) | ₪312,439 (+1.71%) | ₪312,439 (+1.71%) | ₪312,439 (+1.71%) | +6.77 points | +6.77 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
