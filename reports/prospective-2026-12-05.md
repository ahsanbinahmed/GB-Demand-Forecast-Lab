# Prospective forecast evaluation — 5 December 2026

## Current week: 30 November–5 December (partial)

Six scored nights, 24 matched half-hours. Sunday 6 December is not yet scored.

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 24 | 548.71 | -98.12 | +0.00% |
| Demand Correction | 24 | 574.80 | -223.17 | -4.76% |
| Demand Lab | 24 | 536.74 | +140.01 | +2.18% |

## Cumulative: 22 November–5 December

14 nights, 56 matched half-hours; four intervals per night with no missing dates.

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 56 | 452.18 | +161.86 | +0.00% |
| Demand Correction | 56 | 413.28 | +36.82 | +8.60% |
| Demand Lab | 56 | 483.27 | +124.59 | -6.88% |

## All reporting weeks


### Week starting 2026-11-16

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 4 | 137.75 | +137.75 | +0.00% |
| Demand Correction | 4 | 74.03 | +12.71 | +46.26% |
| Demand Lab | 4 | 354.81 | -354.81 | -157.57% |

### Week starting 2026-11-23

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 28 | 414.36 | +388.14 | +0.00% |
| Demand Correction | 28 | 323.29 | +263.10 | +21.98% |
| Demand Lab | 28 | 455.78 | +179.86 | -10.00% |

### Week starting 2026-11-30

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 24 | 548.71 | -98.12 | +0.00% |
| Demand Correction | 24 | 574.80 | -223.17 | -4.76% |
| Demand Lab | 24 | 536.74 | +140.01 | +2.18% |

## Method and evidence

All errors were recalculated from the supplied local interval export and reconciled with every weekly and cumulative summary. Positive bias means actual minus forecast is positive (underforecasting). Negative MAE reduction means worse accuracy than NESO. The first and current reporting weeks are partial.

The export labels all 56 intervals prospective and uses `november-2026-frozen-v1` throughout. This update makes no model, feature or blend-weight changes. The original prediction JSON files for each night were not independently re-audited in this update; the interval export alone does not prove every forecast recording timestamp.

The local status generated 5 December at 12:27 UTC reports 14 scored nights and four predictions for 6 December saved at 09:17:27 UTC, using inputs received at 09:14:02 UTC before the 09:15 input deadline. Forecast saving occurred after the input deadline but before the target night.

NESO is the latest previous-day National Demand Forecast by 09:15 UK time; actual demand is Elexon Initial National Demand Outturn. Demand Correction adds fixed slot adjustments estimated from January–November 2025 errors. Demand Lab uses historical demand, calendar, weather and embedded-wind generation forecasts, without NESO demand forecasts as model inputs.

Historical 2026 results were inspected during model development and are development-influenced backtests, not an untouched independent test. They remain separate from the prospective series. This short prospective sample does not establish long-term superiority. Reduced forecast error does not demonstrate energy, financial or carbon savings.

Only daily aggregates and summary metrics are public. Model code and interval records remain private.

[Daily summaries](../data/prospective_daily_summary.csv) · [Weekly and cumulative MAE and bias](../data/prospective_mae_bias.csv)
