# Prospective forecast evaluation — 29 November 2026

## Week of 23–29 November 2026

Seven scored nights, 28 matched half-hours, midnight–02:00 UK. All seven dates are represented.

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 28 | 414.36 | +388.14 | +0.00% |
| Demand Correction | 28 | 323.29 | +263.10 | +21.98% |
| Demand Lab | 28 | 455.78 | +179.86 | -10.00% |

The fixed correction reduced this week’s MAE by 91.07 MW (21.98%). Demand Lab’s MAE was 41.43 MW higher (10.00% worse) than NESO’s, despite lower positive bias. A smaller bias alone does not imply greater accuracy.

## Cumulative prospective results: 22–29 November

Eight nights, 32 matched half-hours. The first reporting week includes only 22 November.

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 32 | 379.78 | +356.84 | +0.00% |
| Demand Correction | 32 | 292.13 | +231.80 | +23.08% |
| Demand Lab | 32 | 443.16 | +113.03 | -16.69% |

## Interpretation and recording

The frozen model is `november-2026-frozen-v1`; it has not been retuned using these results. Positive bias means actual demand exceeded forecast on average. Negative MAE reduction means worse accuracy than NESO. This is a short prospective sample and does not establish long-term superiority. Historical development backtests remain separate.

Results were recalculated from the user-supplied local interval export and matched to its weekly and cumulative summary. The local status generated 29 November at 12:27 UTC reports eight scored nights and a forecast for 30 November saved at 09:17:29 UTC using inputs received at 09:14:03 UTC, before the 09:15 cutoff. The underlying prediction files for every night were not independently re-audited in this update.

NESO is the latest previous-day National Demand Forecast published by 09:15 UK time; actual demand is Elexon Initial National Demand Outturn. Demand Correction uses fixed slot adjustments estimated in Jan–Nov 2025. Demand Lab uses past demand, calendar, temperature forecasts and public NESO embedded-wind generation forecasts; it does not use NESO’s demand forecast as a predictor.

Only aggregate daily summaries and metrics are published. Private model code and full-resolution local records are excluded. Reduced forecast error is not proven electricity, financial or carbon savings.

[Daily public summaries](../data/prospective_daily_summary.csv) · [Weekly and cumulative MAE/bias](../data/prospective_mae_bias.csv)
