SIGNAL JOURNAL SCORING
----------------------
horizon 3 session(s) | entry rule 'auto' | conviction floor 0.30

Coverage
--------
journal lines read        4872
entries                   4872
  produced a signal       3629
  directional             343  (NEUTRAL: 3286)
  scored                  333
  unscored, pending         10  (too recent — no outcome yet)

Does conviction predict the outcome?
------------------------------------
rank correlation, conviction vs signed return: +0.05 (n=333)

conviction        n   hit rate      mean    median
0.00-0.30         1       0.0%     -0.7%     -0.7%  (thin)
0.30-0.45        87      37.9%     -0.8%     -0.3%
0.45-0.60       148      49.3%     -0.5%     -0.1%
0.60-0.75        79      54.4%     +0.1%     +0.4%
0.75-1.00        18      22.2%     -1.5%     -1.2%

Floor at 0.30 — did it filter the right signals?
  acted on (>= floor)  n=332   hit 46.1%  mean -0.5%
  filtered (< floor)   n=1     hit 0.0%  mean -0.7%
  edge +0.2% — the floor is keeping the better signals
  too few to conclude anything (n=1, want 20+)

Which dimension actually carried information?
---------------------------------------------
Each score against the ticker's raw forward return.

dimension         n     rank corr
news            333         -0.13
technical       333         -0.03
fundamental     333         -0.22
analyst         290         -0.02
insider         290         -0.11

Does the learned blend carry information?
-----------------------------------------
The five scores blended into one, against the ticker's raw forward return.
Every line with a signal and a score counts here, NEUTRAL included: the
blend takes a side on those too. 'learned blend' is the composite as it
was journalled, with whatever weights that cycle had -- the walk-forward
record, never a refit that has seen the return it is judged on.

policy                n  called     rank corr  hit rate
model conviction   3499     332         -0.04     46.1%
equal weights      3499    3226         -0.01     49.9%
learned blend      3108    2935         +0.03     51.6%
  learned composites from fitted weights: 2780; from the equal-weight fallback: 328

  model and blend called opposite directions  n=147   model hit 43.5%  blend hit 56.5%

  READY TO LEAVE SHADOW: the learned blend carries more information than the model's conviction and than equal weights, and was right more often than not

Does conviction fall when the dimensions disagree?
--------------------------------------------------
The prompt requires it. This needs no price data, so it is answerable
from the first cycle onward.

  all dimensions agree   n=1536  mean conviction 0.060
  at least one dissents  n=2093  mean conviction 0.135
  gap -0.075 — conviction is HIGHER when dimensions conflict — the opposite of the instruction
  rank corr, score spread vs conviction: +0.28 (n=3629) (negative is correct)
    ...but spread vs loudest single score: +0.86 (n=3629) — the two are nearly the same series,
    so the raw number above mostly asks 'is something shouting?', and charges
    the model for being confident about a strong signal -- which the prompt asks for.
  holding magnitude fixed:               +0.14 (n=3629) <- THE FINER MEASURE
  The instruction is directional ('bullish news on a technically broken,
  richly valued name'), so what counts is conviction falling when the
  dimensions CONFLICT, not when one of them is merely large.

Is conviction drifting?
-----------------------
A model that creeps toward always-confident makes the floor a no-op.

  first half   n=1814  mean 0.142  above floor 20.1%
  second half  n=1815  mean 0.065  above floor 12.1%
  change -0.077

Input health
------------
  cycles with a context gap  405/4872 (8.3%)
    news unavailable                         384
    fund equity_holdings unavailable         20
    fund bond_holdings unavailable           20
    fund bond_ratings unavailable            20
    fund fund_operations unavailable         20
    fund fund_overview unavailable           20

  bias distribution (3629 signals)
    BULLISH      260  7.2%
    BEARISH       83  2.3%
    NEUTRAL     3286  90.5%
  cycles that produced no signal: 305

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
