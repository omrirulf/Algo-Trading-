# After Israeli tax and in shekels

Record through 2026-12-14, written 2026-12-15T16:20:40.724715+00:00. Rules: pre-registration section 5c, every number in `config/israel_tax.py` (tax 25%; losses also against dividends: on; W-8BEN: yes; surtax: off).

Rates: the Bank of Israel's representative rate, 2026-09-10 to 2026-12-14; 65 day(s) from the Bank of Israel, 3 day(s) from another source: 2026-09-11 (ecb), 2026-09-21 (ecb), 2026-10-27 (ecb). Table SHA-256 `d9a84ea8547b2553585878af04cda5f08c2c0fe73788670d1f5bc951a95a6cca`.

Returns since each book's start. "Tax paid so far" is the tax due on everything sold or received so far; "if sold today" adds every open position sold at the close. "From the $/₪ move" is the shekel return minus the dollar return, before tax and after tax (if sold today).

| | Before tax ($) | After tax, if sold today ($) | After tax, tax paid so far ($) | Before tax (₪) | After tax, if sold today (₪) | After tax, tax paid so far (₪) | From the $/₪ move, before tax | From the $/₪ move, after tax | Tax paid so far (₪) | Tax if sold today (₪) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paper account (real) | $97,906 (−2.09%) | $97,906 (−2.09%) | $97,906 (−2.09%) | ₪324,460 (+7.33%) | ₪324,460 (+7.33%) | ₪324,460 (+7.33%) | +9.42 points | +9.42 points | ₪0 | ₪0 |
| Model fund | $91,956 (−8.04%) | $91,934 (−8.07%) | $91,934 (−8.07%) | ₪304,743 (−0.80%) | ₪304,668 (−0.82%) | ₪304,668 (−0.82%) | +7.24 points | +7.24 points | ₪74 | ₪74 |
| Momentum fund | $95,917 (−4.08%) | $95,912 (−4.09%) | $95,912 (−4.09%) | ₪317,869 (+3.47%) | ₪317,851 (+3.47%) | ₪317,851 (+3.47%) | +7.56 points | +7.56 points | ₪19 | ₪19 |
| Hybrid fund | $96,920 (−3.08%) | $96,483 (−3.52%) | $96,913 (−3.09%) | ₪321,193 (+4.55%) | ₪319,744 (+4.08%) | ₪321,169 (+4.55%) | +7.63 points | +7.60 points | ₪24 | ₪1,448 |
| VT fund | $91,031 (−8.97%) | $91,031 (−8.97%) | $91,031 (−8.97%) | ₪301,678 (−1.80%) | ₪301,678 (−1.80%) | ₪301,678 (−1.80%) | +7.17 points | +7.17 points | ₪0 | ₪0 |

## The after-tax gate (section 5c)

No look reached yet. Each look's test is made once, on the first night from the night the race reaches it on which the look is readable, the rate table is there and the funds' prices reach the look's last close.


## For information only (not a gate)

An actively traded fund needs about 0.82 points a year more before tax to tie with VT held 20 years (6% growth, 2% dividend yield). `python -m analysis.tax_breakeven --table`.
