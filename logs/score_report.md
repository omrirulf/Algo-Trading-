SIGNAL JOURNAL SCORING
----------------------
horizon 3 session(s) | entry rule 'auto' | conviction floor 0.30

Coverage
--------
journal lines read        4472
entries                   4472
  produced a signal       3384
  directional             328  (NEUTRAL: 3056)
  scored                  312
  unscored, pending         16  (too recent — no outcome yet)

Does conviction predict the outcome?
------------------------------------
rank correlation, conviction vs signed return: +0.06 (n=312)

conviction        n   hit rate      mean    median
0.00-0.30         1       0.0%     -0.7%     -0.7%  (thin)
0.30-0.45        79      34.2%     -1.0%     -0.5%
0.45-0.60       137      49.6%     -0.5%     -0.1%
0.60-0.75        77      54.5%     +0.1%     +0.4%
0.75-1.00        18      22.2%     -1.5%     -1.2%

Floor at 0.30 — did it filter the right signals?
  acted on (>= floor)  n=311   hit 45.3%  mean -0.5%
  filtered (< floor)   n=1     hit 0.0%  mean -0.7%
  edge +0.2% — the floor is keeping the better signals
  too few to conclude anything (n=1, want 20+)

Which dimension actually carried information?
---------------------------------------------
Each score against the ticker's raw forward return.

dimension         n     rank corr
news            312         -0.11
technical       312         -0.03
fundamental     312         -0.24
analyst         271         -0.02
insider         269         -0.11

Does the learned blend carry information?
-----------------------------------------
The five scores blended into one, against the ticker's raw forward return.
Every line with a signal and a score counts here, NEUTRAL included: the
blend takes a side on those too. 'learned blend' is the composite as it
was journalled, with whatever weights that cycle had -- the walk-forward
record, never a refit that has seen the return it is judged on.

policy                n  called     rank corr  hit rate
model conviction   3188     311         -0.04     45.3%
equal weights      3188    2940         -0.02     48.4%
learned blend      2797    2638         +0.03     51.4%
  learned composites from fitted weights: 2469; from the equal-weight fallback: 328

  model and blend called opposite directions  n=136   model hit 42.6%  blend hit 57.4%

  READY TO LEAVE SHADOW: the learned blend carries more information than the model's conviction and than equal weights, and was right more often than not

Does conviction fall when the dimensions disagree?
--------------------------------------------------
The prompt requires it. This needs no price data, so it is answerable
from the first cycle onward.

  all dimensions agree   n=1413  mean conviction 0.064
  at least one dissents  n=1971  mean conviction 0.140
  gap -0.076 — conviction is HIGHER when dimensions conflict — the opposite of the instruction
  rank corr, score spread vs conviction: +0.28 (n=3384) (negative is correct)
    ...but spread vs loudest single score: +0.85 (n=3384) — the two are nearly the same series,
    so the raw number above mostly asks 'is something shouting?', and charges
    the model for being confident about a strong signal -- which the prompt asks for.
  holding magnitude fixed:               +0.13 (n=3384) <- THE FINER MEASURE
  The instruction is directional ('bullish news on a technically broken,
  richly valued name'), so what counts is conviction falling when the
  dimensions CONFLICT, not when one of them is merely large.

Is conviction drifting?
-----------------------
A model that creeps toward always-confident makes the floor a no-op.

  first half   n=1692  mean 0.147  above floor 20.5%
  second half  n=1692  mean 0.069  above floor 12.7%
  change -0.078

Input health
------------
  cycles with a context gap  393/4472 (8.8%)
    news unavailable                         372
    fund equity_holdings unavailable         20
    fund bond_holdings unavailable           20
    fund bond_ratings unavailable            20
    fund fund_operations unavailable         20
    fund fund_overview unavailable           20

  bias distribution (3384 signals)
    BULLISH      251  7.4%
    BEARISH       77  2.3%
    NEUTRAL     3056  90.3%
  cycles that produced no signal: 266

How to read this
----------------
* Returns are close-to-close over 3 session(s) and ignore the stop-loss,
  slippage and commission. They measure the signal, not the strategy's P&L.
* Entry rule 'auto': same-session close when the signal fired before the close
  and carried an exact UTC timestamp, next session's close otherwise.
* Anything marked 'too few' has fewer than 20 observations. It is
  arithmetic, not evidence — the sign can flip on one more data point.
* A single earnings day can dominate a small sample; rank correlations are
  used throughout to blunt that, not to eliminate it.
