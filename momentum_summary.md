# Cross-sectional momentum vs. reversion study

NULL RESULT. At no formation horizon is the top-minus-bottom quintile 3m spread distinguishable from zero once the overlapping-hold autocorrelation is accounted for (|t(n_eff)| < 2 everywhere). The data supports NEITHER a tradeable momentum nor a tradeable reversion effect in this cross-section -- consistent with the forward model's near-zero momentum-only IC.

STRATIFIED RE-EXAMINATION (read this with the line above): the pooled null is partly a COMPOSITION artifact. Ranking the same cards inside their own era instead of across the whole cross-section turns 5 pooled horizon(s) directional, and reversion clears the sample-size gates in 2 of 3 eras. After the shared-endpoint (bid-ask-bounce) control, the era-level reversion that survives is Sword & Shield only; momentum survives nowhere (0 momentum cells). This is a POST-HOC subgroup finding on one calendar window with no trading costs applied -- it is not a tradeable signal and does not overturn the pooled null. Full tables, sample sizes and caveats below.

## Method

For each rebalance month T (monthly, expanding as the panel grows), the modeled
universe is ranked into quintiles by its trailing formation return and each card
is held for 3 months. The reported spread is the mean realized 3m log
return of the top (past-winner) quintile minus the bottom (past-loser) quintile.
MOMENTUM buys winners / sells losers; REVERSION is the exact mirror (spread
negated, legs swapped), so the verdict is driven by the SIGN and SIGNIFICANCE of
the momentum spread. Universe: the forward model's modeled cross-section
(build_dataset over MODEL_RARITIES, require_desirability=False). Rebalances with
fewer than 10 priced names, or too few distinct names to form full
quintiles, are dropped.

Formation windows: 1m, 3m, 6m trailing log return, plus a 6m SKIP-1 robustness
variant (form on T-7..T-1, skipping the most recent month to avoid 1-month
microstructure reversal contaminating the momentum signal). All formation
returns use only prices at/<= T; every hold window T -> T+3 is fully realized.

## Overlap-aware significance

Monthly rebalancing with a 3m hold makes consecutive spreads share 2 of 3 hold
months, so the per-rebalance spread series is positively autocorrelated and the
naive sqrt(n) t-stat overstates significance. Following forward.py, the effective
sample size is n_eff = n * (1 - rho) / (1 + rho) (rho = lag-1 autocorrelation of
the spread series, clipped so negative autocorrelation is not rewarded), and the
reported t-statistic is mean / std * sqrt(n_eff). A horizon is called MOMENTUM
only if t(n_eff) >= +2, REVERSION if <= -2,
else NULL.

## Top-minus-bottom quintile spread (momentum convention)

30 rebalance months (2024-04-01 .. 2026-09-01). Spread = winners - losers;
a positive, significant spread supports momentum, a negative one reversion.

| strategy | rebalances | n_eff | mean 3m spread | hit rate | IC autocorr | t (n_eff) | mean turnover | verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| form1m | 30 | 10.843 | -1.6% | 43.3% | 0.469 | -0.775 | 80.8% | null |
| form3m | 28 | 5.141 | -4.9% | 21.4% | 0.690 | -1.185 | 50.1% | null |
| form6m | 25 | 4.935 | -2.4% | 28.0% | 0.670 | -0.943 | 37.7% | null |
| form6m_skip1 | 24 | 8.315 | 1.7% | 62.5% | 0.485 | 0.873 | 37.9% | null |

## Per-quintile monotonicity (pooled 3m hold return by formation quintile)

If momentum were real, the pooled mean hold return should rise monotonically from
Q1 (past losers) to Q5 (past winners); reversion would show the opposite ladder.
"Monotone steps" counts increasing adjacent pairs (out of 4); "rank
corr" is the correlation of quintile index with its pooled mean hold return
(+1 = perfect momentum ladder, -1 = perfect reversion ladder).

| strategy | Q1 (losers) | Q2 | Q3 | Q4 | Q5 (winners) | monotone steps | rank corr |
| --- | --- | --- | --- | --- | --- | --- | --- |
| form1m | -1.2% | 1.1% | 2.4% | 2.1% | -2.1% | 2/4 | -0.100 |
| form3m | 0.6% | 2.6% | 3.7% | 2.1% | -3.3% | 2/4 | -0.300 |
| form6m | 1.8% | 5.3% | 5.6% | 4.1% | -0.1% | 2/4 | -0.300 |
| form6m_skip1 | 0.8% | 4.3% | 6.2% | 4.4% | 2.7% | 2/4 | 0.300 |

## Turnover

Mean one-sided turnover is the fraction of the long (top) and short (bottom)
quintile membership that changes each rebalance (averaged over both legs and all
adjacent month pairs). Higher turnover means the past-return ranking reshuffles
quickly month to month, which both raises trading costs and shortens the shelf
life of any signal.

## Independence from the value backtest

The value backtest (backtest_summary.md) tags a card "overvalued" when its market
price sits well above the forward model's fair value. Those overvalued cards are
drawn disproportionately from THIS study's top (past-winner) quintile -- markedly
so at the longer (6m) formation window -- because a recent price run-up is exactly
what lifts market above fair value. The mirror is NOT symmetric: the "undervalued"
cohort's overlap with the past-loser (bottom) quintile stays close to the ~1/5
random baseline. So the backtest's under-minus-over spread and this
momentum/reversion result partly re-express the SAME recent-run-up cards; read the
"past winners look overvalued and subsequently lag" story as one phenomenon seen
through two lenses, NOT as two independent confirmations.

## Era- and tier-stratified re-examination

A pooled null has two very different explanations: no effect anywhere, or an
effect inside each stratum that pooling washes out. Pooling two eras that sit in
different lifecycle phases means the pooled quintile sort partly sorts cards on
ERA MEMBERSHIP rather than on their return relative to their own peers, which
attenuates the point estimate and inflates the spread series' variance and
autocorrelation (deflating n_eff). The tables below re-run the identical
estimator -- same formation windows, same as-of-T discipline, same overlap-aware
n_eff t-statistic -- inside strata, with quintiles formed WITHIN each stratum.

### How to not over-read a thin slice

A per-era slice of a 441-card panel is small. Every cell carries the sample size
behind it (cards in the stratum, rebalance months, mean priced names per
rebalance, names per quintile leg, and n_eff), and a cell is graded
`insufficient` -- NOT `null` -- unless it clears all three gates:
rebalances >= 8, n_eff >= 4, and
>= 8 names per quintile leg (a leg mean built from three
cards is noise amplification, not a portfolio). `null` means a measurable spread
indistinguishable from zero; `insufficient` means there is not enough
independent data to distinguish anything. Of the 126 cells computed,
39 are graded insufficient.

### Shared-endpoint (bid-ask-bounce) control

Each horizon is paired with a skip-1 twin. The price at T is BOTH the closing
endpoint of the formation return and the opening endpoint of the hold return, so
a measurement error e in P_T raises the formation return by e and lowers the hold
return by e -- mechanically manufacturing a negative, reversion-looking spread
out of pure noise (the classic Blume-Stambaugh / bid-ask-bounce bias). The skip-1
twin forms on T-1-w .. T-1, so its formation window never touches P_T. A
reversion result that survives skip-1 is not explained by the shared endpoint;
one that vanishes very likely is.

### Pooled baseline, and the same universe ranked within era

The second block is the BLOCKED estimator: identical universe, dates and
significance machinery, but cards are ranked inside their era and the per-era
spreads are then averaged (weighted by priced names). Comparing the two blocks
isolates how much of the pooled null is composition rather than absence of
effect.

_Unstratified pooled -- every card ranked against every other card (this is the
same estimator as the headline table above, extended with the skip-1 twins):_

| stratum | cards | formation | rebalances | mean names/rebal | names per leg | n_eff | mean 3m spread | hit rate | t (n_eff) | verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| all cards | 503 | form1m | 30 | 384.167 | 76.833 | 10.843 | -1.6% | 43.3% | -0.775 | null |
| all cards | 503 | form1m_skip1 | 29 | 380.483 | 76.097 | 12.883 | -0.6% | 41.4% | -0.352 | null |
| all cards | 503 | form3m | 28 | 377.000 | 75.400 | 5.141 | -4.9% | 21.4% | -1.185 | null |
| all cards | 503 | form3m_skip1 | 27 | 373.259 | 74.652 | 12.785 | -3.4% | 18.5% | -1.595 | null |
| all cards | 503 | form6m | 25 | 365.920 | 73.184 | 4.935 | -2.4% | 28.0% | -0.943 | null |
| all cards | 503 | form6m_skip1 | 24 | 361.792 | 72.358 | 8.315 | 1.7% | 62.5% | 0.873 | null |

_Era-blocked -- same cards, same dates, same n_eff machinery; only the RANKING
moves inside the era:_

| stratum | cards | formation | rebalances | mean names/rebal | names per leg | n_eff | mean 3m spread | hit rate | t (n_eff) | verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| within-era ranking | 503 | form1m | 30 | 384.167 | 76.833 | 22.761 | -4.8% | 13.3% | -4.923 | reversion |
| within-era ranking | 503 | form1m_skip1 | 29 | 380.483 | 76.097 | 18.798 | -3.3% | 24.1% | -3.264 | reversion |
| within-era ranking | 503 | form3m | 28 | 377.000 | 75.400 | 6.984 | -8.0% | 10.7% | -3.291 | reversion |
| within-era ranking | 503 | form3m_skip1 | 27 | 373.259 | 74.652 | 19.010 | -5.7% | 11.1% | -4.726 | reversion |
| within-era ranking | 503 | form6m | 25 | 365.920 | 73.184 | 4.281 | -5.3% | 16.0% | -2.258 | reversion |
| within-era ranking | 503 | form6m_skip1 | 24 | 361.792 | 72.358 | 5.267 | -0.1% | 50.0% | -0.057 | null |

### By era (sets.series)

| stratum | cards | formation | rebalances | mean names/rebal | names per leg | n_eff | mean 3m spread | hit rate | t (n_eff) | verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Scarlet & Violet | 247 | form1m | 30 | 203.633 | 40.727 | 25.220 | -5.1% | 33.3% | -3.790 | reversion |
| Scarlet & Violet | 247 | form1m_skip1 | 29 | 202.138 | 40.428 | 25.567 | -2.0% | 44.8% | -1.674 | null |
| Scarlet & Violet | 247 | form3m | 28 | 200.536 | 40.107 | 14.566 | -6.6% | 21.4% | -3.449 | reversion |
| Scarlet & Violet | 247 | form3m_skip1 | 27 | 198.815 | 39.763 | 15.701 | -3.0% | 18.5% | -1.640 | null |
| Scarlet & Violet | 247 | form6m | 25 | 194.960 | 38.992 | 8.758 | -2.2% | 44.0% | -0.911 | null |
| Scarlet & Violet | 247 | form6m_skip1 | 24 | 192.792 | 38.558 | 6.300 | 2.3% | 58.3% | 0.752 | null |
| Sword & Shield | 163 | form1m | 30 | 163.000 | 32.600 | 30.000 | -5.2% | 13.3% | -5.360 | reversion |
| Sword & Shield | 163 | form1m_skip1 | 29 | 163.000 | 32.600 | 11.749 | -4.6% | 24.1% | -2.356 | reversion |
| Sword & Shield | 163 | form3m | 28 | 163.000 | 32.600 | 5.723 | -9.7% | 3.6% | -3.223 | reversion |
| Sword & Shield | 163 | form3m_skip1 | 27 | 163.000 | 32.600 | 7.751 | -8.1% | 3.7% | -3.536 | reversion |
| Sword & Shield | 163 | form6m | 25 | 163.000 | 32.600 | 5.887 | -8.8% | 8.0% | -3.198 | reversion |
| Sword & Shield | 163 | form6m_skip1 | 24 | 163.000 | 32.600 | 8.968 | -2.7% | 37.5% | -1.254 | null |
| Mega Evolution | 93 | form1m | 11 | 47.818 | 9.564 | 11.000 | 1.2% | 54.5% | 0.267 | null |
| Mega Evolution | 93 | form1m_skip1 | 10 | 44.500 | 8.900 | 10.000 | 4.4% | 60.0% | 1.237 | null |
| Mega Evolution | 93 | form3m | 9 | 41.889 | 8.378 | 7.666 | -0.9% | 44.4% | -0.169 | null |
| Mega Evolution | 93 | form3m_skip1 | 8 | 38.625 | 7.725 | 8.000 | -1.9% | 37.5% | -0.286 | insufficient (leg<8) |
| Mega Evolution | 93 | form6m | 6 | 33.167 | 6.633 | 6.000 | -2.3% | 50.0% | -0.918 | insufficient (rebalances<8, leg<8) |
| Mega Evolution | 93 | form6m_skip1 | 5 | 28.800 | 5.760 | 5.000 | -0.3% | 60.0% | -0.062 | insufficient (rebalances<8, leg<8) |

### By rarity tier (crosses eras, so not era-confounded)

`chase` is the top slot in each era (Special Illustration Rare / Hyper Rare /
Mega Hyper Rare / Rare Secret / Rare Rainbow); `wider full-art` is Ultra Rare +
Rare Ultra. Both tiers draw from both eras.

| stratum | cards | formation | rebalances | mean names/rebal | names per leg | n_eff | mean 3m spread | hit rate | t (n_eff) | verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| wider full-art | 266 | form1m | 30 | 217.533 | 43.507 | 17.794 | -4.5% | 26.7% | -2.471 | reversion |
| wider full-art | 266 | form1m_skip1 | 29 | 215.862 | 43.172 | 23.644 | -1.0% | 31.0% | -0.739 | null |
| wider full-art | 266 | form3m | 28 | 214.357 | 42.871 | 5.714 | -5.7% | 28.6% | -1.416 | null |
| wider full-art | 266 | form3m_skip1 | 27 | 212.741 | 42.548 | 10.531 | -1.4% | 51.9% | -0.556 | null |
| wider full-art | 266 | form6m | 25 | 209.760 | 41.952 | 6.268 | -4.8% | 32.0% | -1.463 | null |
| wider full-art | 266 | form6m_skip1 | 24 | 208.083 | 41.617 | 7.055 | 0.1% | 45.8% | 0.034 | null |
| chase | 237 | form1m | 30 | 166.633 | 33.327 | 9.992 | 2.8% | 56.7% | 0.946 | null |
| chase | 237 | form1m_skip1 | 29 | 164.621 | 32.924 | 11.769 | -0.2% | 48.3% | -0.058 | null |
| chase | 237 | form3m | 28 | 162.643 | 32.529 | 10.515 | -2.8% | 28.6% | -0.802 | null |
| chase | 237 | form3m_skip1 | 27 | 160.519 | 32.104 | 18.403 | -4.1% | 29.6% | -1.954 | null |
| chase | 237 | form6m | 25 | 156.160 | 31.232 | 8.213 | 0.6% | 52.0% | 0.217 | null |
| chase | 237 | form6m_skip1 | 24 | 153.708 | 30.742 | 9.376 | 3.5% | 66.7% | 1.565 | null |

### Era x rarity tier

The only cut that can separate an era effect from a rarity-tier effect, because
each era contributes both tiers.

| stratum | cards | formation | rebalances | mean names/rebal | names per leg | n_eff | mean 3m spread | hit rate | t (n_eff) | verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Scarlet & Violet / wider full-art | 125 | form1m | 30 | 105.700 | 21.140 | 30.000 | -8.8% | 16.7% | -4.956 | reversion |
| Scarlet & Violet / wider full-art | 125 | form1m_skip1 | 29 | 105.034 | 21.007 | 29.000 | -1.7% | 37.9% | -1.105 | null |
| Scarlet & Violet / wider full-art | 125 | form3m | 28 | 104.321 | 20.864 | 13.011 | -7.9% | 21.4% | -2.424 | reversion |
| Scarlet & Violet / wider full-art | 125 | form3m_skip1 | 27 | 103.556 | 20.711 | 16.304 | -0.1% | 55.6% | -0.034 | null |
| Scarlet & Violet / wider full-art | 125 | form6m | 25 | 101.840 | 20.368 | 8.111 | -4.5% | 40.0% | -1.441 | null |
| Scarlet & Violet / wider full-art | 125 | form6m_skip1 | 24 | 100.875 | 20.175 | 11.131 | -1.0% | 50.0% | -0.367 | null |
| Scarlet & Violet / chase | 122 | form1m | 30 | 97.933 | 19.587 | 14.436 | 0.5% | 46.7% | 0.161 | null |
| Scarlet & Violet / chase | 122 | form1m_skip1 | 29 | 97.103 | 19.421 | 16.073 | 0.3% | 41.4% | 0.152 | null |
| Scarlet & Violet / chase | 122 | form3m | 28 | 96.214 | 19.243 | 14.443 | -3.2% | 28.6% | -1.251 | null |
| Scarlet & Violet / chase | 122 | form3m_skip1 | 27 | 95.259 | 19.052 | 24.087 | -2.5% | 37.0% | -1.408 | null |
| Scarlet & Violet / chase | 122 | form6m | 25 | 93.120 | 18.624 | 5.991 | 3.5% | 56.0% | 0.771 | null |
| Scarlet & Violet / chase | 122 | form6m_skip1 | 24 | 91.917 | 18.383 | 5.494 | 6.7% | 66.7% | 1.332 | null |
| Sword & Shield / wider full-art | 104 | form1m | 30 | 104.000 | 20.800 | 30.000 | -6.0% | 23.3% | -4.305 | reversion |
| Sword & Shield / wider full-art | 104 | form1m_skip1 | 29 | 104.000 | 20.800 | 16.750 | -3.4% | 27.6% | -1.736 | null |
| Sword & Shield / wider full-art | 104 | form3m | 28 | 104.000 | 20.800 | 7.356 | -9.7% | 21.4% | -2.864 | reversion |
| Sword & Shield / wider full-art | 104 | form3m_skip1 | 27 | 104.000 | 20.800 | 8.864 | -7.0% | 25.9% | -3.285 | reversion |
| Sword & Shield / wider full-art | 104 | form6m | 25 | 104.000 | 20.800 | 8.598 | -9.1% | 16.0% | -3.175 | reversion |
| Sword & Shield / wider full-art | 104 | form6m_skip1 | 24 | 104.000 | 20.800 | 13.065 | -3.1% | 41.7% | -1.449 | null |
| Sword & Shield / chase | 59 | form1m | 30 | 59.000 | 11.800 | 28.425 | -2.8% | 30.0% | -2.981 | reversion |
| Sword & Shield / chase | 59 | form1m_skip1 | 29 | 59.000 | 11.800 | 10.511 | -6.1% | 17.2% | -2.226 | reversion |
| Sword & Shield / chase | 59 | form3m | 28 | 59.000 | 11.800 | 9.942 | -9.7% | 7.1% | -3.021 | reversion |
| Sword & Shield / chase | 59 | form3m_skip1 | 27 | 59.000 | 11.800 | 6.253 | -10.0% | 18.5% | -2.202 | reversion |
| Sword & Shield / chase | 59 | form6m | 25 | 59.000 | 11.800 | 6.340 | -8.5% | 12.0% | -2.585 | reversion |
| Sword & Shield / chase | 59 | form6m_skip1 | 24 | 59.000 | 11.800 | 10.298 | -3.7% | 33.3% | -1.684 | null |
| Mega Evolution / chase | 56 | form1m | 9 | 30.556 | 6.111 | 9.000 | 5.7% | 77.8% | 2.745 | insufficient (leg<8) |
| Mega Evolution / chase | 56 | form1m_skip1 | 8 | 28.875 | 5.775 | 8.000 | 5.2% | 50.0% | 1.331 | insufficient (leg<8) |
| Mega Evolution / chase | 56 | form3m | 7 | 27.429 | 5.486 | 1.705 | 6.3% | 71.4% | 0.701 | insufficient (rebalances<8, n_eff<4, leg<8) |
| Mega Evolution / chase | 56 | form3m_skip1 | 6 | 25.500 | 5.100 | 6.000 | 4.5% | 66.7% | 1.249 | insufficient (rebalances<8, leg<8) |
| Mega Evolution / chase | 56 | form6m | 4 | 21.250 | 4.250 | 4.000 | 9.9% | 100.0% | 1.795 | insufficient (rebalances<8, leg<8) |
| Mega Evolution / chase | 56 | form6m_skip1 | 3 | 17.000 | 3.400 | 1.000 | 11.4% | 100.0% | 1.301 | insufficient (rebalances<8, n_eff<4, leg<8) |
| Mega Evolution / wider full-art | 37 | form1m | 11 | 21.364 | 4.273 | 11.000 | -1.1% | 36.4% | -0.205 | insufficient (leg<8) |
| Mega Evolution / wider full-art | 37 | form1m_skip1 | 10 | 19.800 | 3.960 | 6.496 | 3.2% | 50.0% | 0.434 | insufficient (leg<8) |
| Mega Evolution / wider full-art | 37 | form3m | 9 | 18.778 | 3.756 | 9.000 | -1.0% | 33.3% | -0.241 | insufficient (leg<8) |
| Mega Evolution / wider full-art | 37 | form3m_skip1 | 8 | 17.500 | 3.500 | 8.000 | 2.4% | 50.0% | 0.523 | insufficient (leg<8) |
| Mega Evolution / wider full-art | 37 | form6m | 6 | 16.333 | 3.267 | 6.000 | -2.4% | 33.3% | -0.447 | insufficient (rebalances<8, leg<8) |
| Mega Evolution / wider full-art | 37 | form6m_skip1 | 5 | 15.400 | 3.080 | 4.323 | 4.0% | 60.0% | 0.559 | insufficient (rebalances<8, leg<8) |

### By raw printed rarity (ERA-CONFOUNDED -- read with care)

Rarity is nested inside era in this universe: "Rare Ultra", "Rare Secret" and
"Rare Rainbow" occur only in Sword & Shield, and "Hyper Rare" only in Scarlet &
Violet. A directional cell here therefore cannot be attributed to rarity rather
than to its era. Reported for completeness only.

| stratum | cards | formation | rebalances | mean names/rebal | names per leg | n_eff | mean 3m spread | hit rate | t (n_eff) | verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ultra Rare | 162 | form1m | 30 | 113.533 | 22.707 | 28.712 | -6.3% | 26.7% | -3.019 | reversion |
| Ultra Rare | 162 | form1m_skip1 | 29 | 111.862 | 22.372 | 29.000 | 0.8% | 48.3% | 0.437 | null |
| Ultra Rare | 162 | form3m | 28 | 110.357 | 22.071 | 10.263 | -5.8% | 32.1% | -1.544 | null |
| Ultra Rare | 162 | form3m_skip1 | 27 | 108.741 | 21.748 | 22.390 | 1.7% | 66.7% | 0.855 | null |
| Ultra Rare | 162 | form6m | 25 | 105.760 | 21.152 | 8.809 | -3.1% | 44.0% | -1.071 | null |
| Ultra Rare | 162 | form6m_skip1 | 24 | 104.083 | 20.817 | 12.023 | -0.0% | 54.2% | -0.001 | null |
| Special Illustration Rare | 136 | form1m | 30 | 78.433 | 15.687 | 9.859 | 4.8% | 56.7% | 1.185 | null |
| Special Illustration Rare | 136 | form1m_skip1 | 29 | 76.793 | 15.359 | 11.542 | 2.2% | 58.6% | 0.634 | null |
| Special Illustration Rare | 136 | form3m | 28 | 75.179 | 15.036 | 13.305 | -0.2% | 50.0% | -0.051 | null |
| Special Illustration Rare | 136 | form3m_skip1 | 27 | 73.444 | 14.689 | 19.001 | -1.8% | 48.1% | -0.632 | null |
| Special Illustration Rare | 136 | form6m | 25 | 69.880 | 13.976 | 7.126 | 3.1% | 60.0% | 0.629 | null |
| Special Illustration Rare | 136 | form6m_skip1 | 24 | 67.875 | 13.575 | 8.532 | 5.8% | 66.7% | 1.444 | null |
| Rare Ultra | 104 | form1m | 30 | 104.000 | 20.800 | 30.000 | -6.0% | 23.3% | -4.305 | reversion |
| Rare Ultra | 104 | form1m_skip1 | 29 | 104.000 | 20.800 | 16.750 | -3.4% | 27.6% | -1.736 | null |
| Rare Ultra | 104 | form3m | 28 | 104.000 | 20.800 | 7.356 | -9.7% | 21.4% | -2.864 | reversion |
| Rare Ultra | 104 | form3m_skip1 | 27 | 104.000 | 20.800 | 8.864 | -7.0% | 25.9% | -3.285 | reversion |
| Rare Ultra | 104 | form6m | 25 | 104.000 | 20.800 | 8.598 | -9.1% | 16.0% | -3.175 | reversion |
| Rare Ultra | 104 | form6m_skip1 | 24 | 104.000 | 20.800 | 13.065 | -3.1% | 41.7% | -1.449 | null |
| Rare Rainbow | 44 | form1m | 30 | 44.000 | 8.800 | 22.873 | -2.5% | 40.0% | -1.675 | null |
| Rare Rainbow | 44 | form1m_skip1 | 29 | 44.000 | 8.800 | 13.113 | -5.5% | 31.0% | -1.968 | null |
| Rare Rainbow | 44 | form3m | 28 | 44.000 | 8.800 | 9.036 | -8.7% | 21.4% | -2.246 | reversion |
| Rare Rainbow | 44 | form3m_skip1 | 27 | 44.000 | 8.800 | 7.064 | -9.4% | 22.2% | -2.045 | reversion |
| Rare Rainbow | 44 | form6m | 25 | 44.000 | 8.800 | 12.303 | -6.7% | 20.0% | -3.039 | reversion |
| Rare Rainbow | 44 | form6m_skip1 | 24 | 44.000 | 8.800 | 10.471 | -2.4% | 29.2% | -0.882 | null |
| Hyper Rare | 33 | form1m | 30 | 27.600 | 5.520 | 16.929 | -0.3% | 50.0% | -0.114 | insufficient (leg<8) |
| Hyper Rare | 33 | form1m_skip1 | 29 | 27.414 | 5.483 | 19.153 | 3.9% | 62.1% | 1.494 | insufficient (leg<8) |
| Hyper Rare | 33 | form3m | 28 | 27.214 | 5.443 | 15.470 | -3.4% | 42.9% | -1.234 | insufficient (leg<8) |
| Hyper Rare | 33 | form3m_skip1 | 27 | 27.000 | 5.400 | 19.796 | -0.9% | 37.0% | -0.407 | insufficient (leg<8) |
| Hyper Rare | 33 | form6m | 25 | 26.520 | 5.304 | 8.027 | -3.0% | 36.0% | -0.778 | insufficient (leg<8) |
| Hyper Rare | 33 | form6m_skip1 | 24 | 26.250 | 5.250 | 9.294 | 0.6% | 33.3% | 0.160 | insufficient (leg<8) |
| Rare Secret | 15 | form1m | 30 | 15.000 | 3.000 | 30.000 | -6.5% | 36.7% | -1.917 | insufficient (leg<8) |
| Rare Secret | 15 | form1m_skip1 | 29 | 15.000 | 3.000 | 29.000 | -9.0% | 37.9% | -3.326 | insufficient (leg<8) |
| Rare Secret | 15 | form3m | 28 | 15.000 | 3.000 | 23.931 | -13.5% | 17.9% | -4.536 | insufficient (leg<8) |
| Rare Secret | 15 | form3m_skip1 | 27 | 15.000 | 3.000 | 21.191 | -9.9% | 25.9% | -2.650 | insufficient (leg<8) |
| Rare Secret | 15 | form6m | 25 | 15.000 | 3.000 | 18.897 | -13.9% | 16.0% | -3.754 | insufficient (leg<8) |
| Rare Secret | 15 | form6m_skip1 | 24 | 15.000 | 3.000 | 20.783 | -5.1% | 37.5% | -1.384 | insufficient (leg<8) |
| Mega Hyper Rare | 7 | form1m | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Mega Hyper Rare | 7 | form1m_skip1 | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Mega Hyper Rare | 7 | form3m | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Mega Hyper Rare | 7 | form3m_skip1 | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Mega Hyper Rare | 7 | form6m | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Mega Hyper Rare | 7 | form6m_skip1 | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Futuristic Rare | 2 | form1m | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Futuristic Rare | 2 | form1m_skip1 | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Futuristic Rare | 2 | form3m | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Futuristic Rare | 2 | form3m_skip1 | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Futuristic Rare | 2 | form6m | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |
| Futuristic Rare | 2 | form6m_skip1 | 0 | n/a | n/a | 0.000 | n/a | n/a | n/a | insufficient (rebalances<8, n_eff<4, leg<8) |

### Shared-endpoint control, cell by cell

Only cells that clear the gates AND report a direction are listed -- they are the
only claims that need controlling.

| stratum | cards | horizon | base spread | base t(n_eff) | skip-1 spread | skip-1 t(n_eff) | abs ratio skip-1/base | reading |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| within-era ranking | 503 | 1m | -4.8% | -4.923 | -3.3% | -3.264 | 0.678 | SURVIVES the shared-endpoint control |
| within-era ranking | 503 | 3m | -8.0% | -3.291 | -5.7% | -4.726 | 0.715 | SURVIVES the shared-endpoint control |
| within-era ranking | 503 | 6m | -5.3% | -2.258 | -0.1% | -0.057 | 0.026 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Scarlet & Violet | 247 | 1m | -5.1% | -3.790 | -2.0% | -1.674 | 0.396 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Scarlet & Violet | 247 | 3m | -6.6% | -3.449 | -3.0% | -1.640 | 0.462 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Sword & Shield | 163 | 1m | -5.2% | -5.360 | -4.6% | -2.356 | 0.878 | SURVIVES the shared-endpoint control |
| Sword & Shield | 163 | 3m | -9.7% | -3.223 | -8.1% | -3.536 | 0.834 | SURVIVES the shared-endpoint control |
| Sword & Shield | 163 | 6m | -8.8% | -3.198 | -2.7% | -1.254 | 0.314 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| wider full-art | 266 | 1m | -4.5% | -2.471 | -1.0% | -0.739 | 0.217 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Scarlet & Violet / wider full-art | 125 | 1m | -8.8% | -4.956 | -1.7% | -1.105 | 0.194 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Scarlet & Violet / wider full-art | 125 | 3m | -7.9% | -2.424 | -0.1% | -0.034 | 0.011 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Sword & Shield / wider full-art | 104 | 1m | -6.0% | -4.305 | -3.4% | -1.736 | 0.563 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Sword & Shield / wider full-art | 104 | 3m | -9.7% | -2.864 | -7.0% | -3.285 | 0.722 | SURVIVES the shared-endpoint control |
| Sword & Shield / wider full-art | 104 | 6m | -9.1% | -3.175 | -3.1% | -1.449 | 0.341 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Sword & Shield / chase | 59 | 1m | -2.8% | -2.981 | -6.1% | -2.226 | 2.140 | SURVIVES the shared-endpoint control |
| Sword & Shield / chase | 59 | 3m | -9.7% | -3.021 | -10.0% | -2.202 | 1.037 | SURVIVES the shared-endpoint control |
| Sword & Shield / chase | 59 | 6m | -8.5% | -2.585 | -3.7% | -1.684 | 0.435 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Ultra Rare | 162 | 1m | -6.3% | -3.019 | 0.8% | 0.437 | 0.130 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Rare Ultra | 104 | 1m | -6.0% | -4.305 | -3.4% | -1.736 | 0.563 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Rare Ultra | 104 | 3m | -9.7% | -2.864 | -7.0% | -3.285 | 0.722 | SURVIVES the shared-endpoint control |
| Rare Ultra | 104 | 6m | -9.1% | -3.175 | -3.1% | -1.449 | 0.341 | vanishes without P_T -- consistent with a shared-endpoint artifact |
| Rare Rainbow | 44 | 3m | -8.7% | -2.246 | -9.4% | -2.045 | 1.083 | SURVIVES the shared-endpoint control |
| Rare Rainbow | 44 | 6m | -6.7% | -3.039 | -2.4% | -0.882 | 0.358 | vanishes without P_T -- consistent with a shared-endpoint artifact |

## Honest stratified conclusion

THE POOLED NULL IS PARTLY A COMPOSITION ARTIFACT -- BUT WHAT SURVIVES IS NARROW AND POST-HOC. Every unstratified pooled horizon is null. Ranking the SAME 441 cards inside their own era and averaging the per-era spreads (the blocked estimator: identical universe, dates and n_eff machinery, only the ranking changes) is directional at form1m, form1m_skip1, form3m, form3m_skip1, form6m. form1m: pooled -1.6% (t -0.775, null) vs era-blocked -4.8% (t -4.923, reversion); form1m_skip1: pooled -0.6% (t -0.352, null) vs era-blocked -3.3% (t -3.264, reversion); form3m: pooled -4.9% (t -1.185, null) vs era-blocked -8.0% (t -3.291, reversion); form3m_skip1: pooled -3.4% (t -1.595, null) vs era-blocked -5.7% (t -4.726, reversion); form6m: pooled -2.4% (t -0.943, null) vs era-blocked -5.3% (t -2.258, reversion); form6m_skip1: pooled 1.7% (t 0.873, null) vs era-blocked -0.1% (t -0.057, null). So a large part of the pooled null was the pooled quintile sort ranking cards against a mixed-era field rather than against their own peers.

By era, reversion clears every sample-size gate in 2 of 3 eras (Scarlet & Violet, Sword & Shield): Scarlet & Violet @ form1m (-5.1%, t(n_eff) -3.790, 30 rebalances, n_eff 25.220, 247 cards); Scarlet & Violet @ form3m (-6.6%, t(n_eff) -3.449, 28 rebalances, n_eff 14.566, 247 cards); Sword & Shield @ form1m (-5.2%, t(n_eff) -5.360, 30 rebalances, n_eff 30.000, 163 cards); Sword & Shield @ form1m_skip1 (-4.6%, t(n_eff) -2.356, 29 rebalances, n_eff 11.749, 163 cards); Sword & Shield @ form3m (-9.7%, t(n_eff) -3.223, 28 rebalances, n_eff 5.723, 163 cards); Sword & Shield @ form3m_skip1 (-8.1%, t(n_eff) -3.536, 27 rebalances, n_eff 7.751, 163 cards); Sword & Shield @ form6m (-8.8%, t(n_eff) -3.198, 25 rebalances, n_eff 5.887, 163 cards).

Beyond the era cut, 27 of the 114 stratum cells report reversion and 0 report momentum after gating. Those cells are NOT independent of each other -- the era x tier and raw-rarity cells are subsets of the same cards as the era cells (raw rarity is nested inside era here), so counting them as separate confirmations would double-count the same months and the same cards.

SHARED-ENDPOINT CONTROL -- the decisive filter. 9 of the 32 directional cells form on a window that never touches the price at T, so they are not explainable by measurement error in the single price that is shared between the formation and hold returns. At the era level that is: Sword & Shield @ form1m_skip1 (-4.6%, t(n_eff) -2.356, 29 rebalances, n_eff 11.749, 163 cards); Sword & Shield @ form3m_skip1 (-8.1%, t(n_eff) -3.536, 27 rebalances, n_eff 7.751, 163 cards). Every other directional cell has P_T as both the closing endpoint of its formation return and the opening endpoint of its hold return, where any error in that one monthly price mechanically manufactures a negative, reversion-looking spread (Blume-Stambaugh / bid-ask bounce).

NO stratum at any horizon supports MOMENTUM, at any formation window, with or without the endpoint control. Nothing here resurrects a tradeable-momentum claim; there is none.

Caveats that apply to every cell above. (1) POST-HOC: this stratification was run AFTER the pooled result came back null. A subgroup effect found that way is a materially weaker claim than a pre-registered one, and it is the correct reading that this is a hypothesis about where to look next, not a measured effect. (2) NOT INDEPENDENT REPLICATIONS: every stratum is cut from ONE panel over ONE calendar window, so two strata agreeing mostly tells you they lived through the same months. (3) ERA-CONFOUNDED RARITY: the SWSH rarity strings occur only in SWSH and the SV ones only in SV/ME, so a raw-rarity cell cannot be attributed to rarity rather than era; only the era x tier cross can separate them. (4) MULTIPLICITY: 87 cells cleared the gates and were read for significance; some directional cells are expected by chance, and because the cells overlap heavily no clean multiplicity correction exists. (5) NO COSTS: nothing here is net of fees, spread or shipping, and the quintile legs reshuffle most of their membership every month.

BOTTOM LINE: there is still NO tradeable momentum. The reversion that appears inside strata is real in the data but post-hoc, cost-free, endpoint-sensitive, and concentrated in the slices flagged above -- it is reported because it is what the data says, not because it is actionable.

Per-(dimension, stratum, strategy) detail with every sample-size column:
momentum_strata.csv (same directory).


## Honest conclusion (pooled)

NULL RESULT. At no formation horizon is the top-minus-bottom quintile 3m spread distinguishable from zero once the overlapping-hold autocorrelation is accounted for (|t(n_eff)| < 2 everywhere). The data supports NEITHER a tradeable momentum nor a tradeable reversion effect in this cross-section -- consistent with the forward model's near-zero momentum-only IC.

Per-(strategy, side, rebalance) detail: momentum_results.csv (same directory).
Reversion rows are the algebraic mirror of the momentum rows (spread negated,
long/short legs swapped) and are NOT independent evidence.
