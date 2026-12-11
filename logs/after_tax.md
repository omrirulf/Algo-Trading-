# After Israeli tax and in shekels

Record through 2026-12-10, written 2026-12-11T11:54:04.425490+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-10; 63 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `be67ddbf52d3f9c82566cea38b53e5e851a788b552d8ffec853c46b0637a6241`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $97,513 (−2.49%) | $97,513 (−2.49%) | $97,513 (−2.49%) | ₪320,329 (+5.96%) | ₪320,329 (+5.96%) | ₪320,329 (+5.96%) | +8.45 points | +8.45 points | ₪0 | ₪0 |
| Model fund | $92,315 (−7.68%) | $92,293 (−7.71%) | $92,293 (−7.71%) | ₪303,256 (−1.28%) | ₪303,182 (−1.31%) | ₪303,182 (−1.31%) | +6.40 points | +6.40 points | ₪74 | ₪74 |
| Momentum fund | $95,367 (−4.63%) | $95,362 (−4.64%) | $95,362 (−4.64%) | ₪313,282 (+1.98%) | ₪313,264 (+1.97%) | ₪313,264 (+1.97%) | +6.61 points | +6.61 points | ₪19 | ₪19 |
| Hybrid fund | $96,366 (−3.63%) | $95,974 (−4.03%) | $96,359 (−3.64%) | ₪316,564 (+3.05%) | ₪315,273 (+2.63%) | ₪316,540 (+3.04%) | +6.68 points | +6.65 points | ₪24 | ₪1,291 |
| VT fund | $91,880 (−8.12%) | $91,880 (−8.12%) | $91,880 (−8.12%) | ₪301,827 (−1.75%) | ₪301,827 (−1.75%) | ₪301,827 (−1.75%) | +6.37 points | +6.37 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
