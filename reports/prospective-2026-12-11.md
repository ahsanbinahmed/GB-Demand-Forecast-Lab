# Prospective forecast evaluation — 11 December 2026

## Current week: 7–11 December (partial)

Five scored nights, 20 matched half-hours. Saturday and Sunday are not yet scored.

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 20 | 292.85 | -3.15 | +0.00% |
| Demand Correction | 20 | 313.29 | -128.19 | -6.98% |
| Demand Lab | 20 | 384.05 | -127.47 | -31.14% |

NESO has the lowest MAE this partial week. Demand Correction has 6.98% higher MAE and Demand Lab has 31.14% higher MAE than NESO.

## Cumulative: 22 November–11 December

20 nights, 80 matched half-hours; four intervals per night with no missing dates.

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 80 | 405.77 | +102.05 | +0.00% |
| Demand Correction | 80 | 386.85 | -22.99 | +4.66% |
| Demand Lab | 80 | 437.52 | +57.08 | -7.82% |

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
| NESO original | 28 | 516.14 | -114.00 | +0.00% |
| Demand Correction | 28 | 547.63 | -239.04 | -6.10% |
| Demand Lab | 28 | 469.28 | +124.97 | +9.08% |

### Week starting 2026-12-07

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 20 | 292.85 | -3.15 | +0.00% |
| Demand Correction | 20 | 313.29 | -128.19 | -6.98% |
| Demand Lab | 20 | 384.05 | -127.47 | -31.14% |

## Method and evidence

All errors were recalculated from the supplied local interval export and reconciled with every weekly and cumulative summary. Positive bias means actual minus forecast is positive (underforecasting). Negative MAE reduction means worse accuracy than NESO. The first and current reporting weeks are partial.

The export labels all 80 intervals prospective and uses `november-2026-frozen-v1` throughout. This update makes no model, feature or blend-weight changes. The original prediction JSON files for each night were not independently re-audited in this update; the interval export alone does not prove every forecast recording timestamp.

The local status generated 11 December at 09:25 UTC reports 20 scored nights and four predictions for 12 December saved at 09:17:30 UTC, using inputs received at 09:14:03 UTC before the 09:15 input deadline. Forecast saving occurred after the input deadline but before the target night.

NESO is the latest previous-day National Demand Forecast by 09:15 UK time; actual demand is Elexon Initial National Demand Outturn. Demand Correction adds fixed slot adjustments estimated from January–November 2025 errors. Demand Lab uses historical demand, calendar, weather and embedded-wind generation forecasts, without NESO demand forecasts as model inputs.

Historical 2026 results were inspected during model development and are development-influenced backtests, not an untouched independent test. They remain separate from the prospective series. This short prospective sample does not establish long-term superiority. Reduced forecast error does not demonstrate energy, financial or carbon savings.

Only daily aggregates and summary metrics are public. Model code and interval records remain private.

[Daily summaries](../data/prospective_daily_summary.csv) · [Weekly and cumulative MAE and bias](../data/prospective_mae_bias.csv)
