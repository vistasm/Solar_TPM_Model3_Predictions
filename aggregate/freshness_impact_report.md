# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-08 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (66.7%) is 28.2% HIGHER than DEGRADED (38.5%) — fresher data is helping
🟢 **X+**: FRESH precision (12.5%) is 12.5% HIGHER than DEGRADED (0.0%) — fresher data is helping

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.5 | 23.1% | 0.514 | 0.3 |       89 | 66.7% |  36.8% | 1.6× | 13.7% |   0.4270 |
|       OK |   51 |   36.2 | 13.7% | 0.429 | 0.1 |       50 | 42.9% |  42.9% | 3.1× | 9.3% |   0.1400 |
| DEGRADED |  132 |  114.3 | 9.8% | 0.389 | 0.1 |      131 | 38.5% |  20.0% | 2.0× | 7.5% |   0.1908 |
|      ALL |  274 |   66.0 | 15.0% | 0.438 | 0.2 |      270 | 53.7% |  31.4% | 2.1× | 9.5% |   0.2593 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.5 | 11.0% | 0.494 | 0.1 |       89 | 40.0% |  30.8% | 2.7× | 7.9% |   0.1461 |
|       OK |   51 |   36.2 | 3.9% | 0.371 | 0.0 |       50 | 0.0% |      - |    - | 4.0% |   0.0000 |
| DEGRADED |  132 |  114.3 | 3.8% | 0.331 | 0.0 |      131 | 40.0% |  40.0% | 10.5× | 2.4% |   0.0382 |
|      ALL |  274 |   66.0 | 6.2% | 0.393 | 0.1 |      270 | 35.3% |  33.3% | 5.3× | 4.4% |   0.0667 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.5 | 8.8% | 0.385 | 0.1 |       89 | 12.5% |  20.0% | 2.2× | 8.3% |   0.0562 |
|       OK |   51 |   36.2 | 5.9% | 0.339 | 0.1 |       50 | 0.0% |      - |    - | 6.0% |   0.0000 |
| DEGRADED |  132 |  114.3 | 3.8% | 0.264 | 0.0 |      131 | 0.0% |   0.0% |    - | 3.9% |   0.0076 |
|      ALL |  274 |   66.0 | 5.8% | 0.318 | 0.1 |      270 | 6.2% |  16.7% | 2.8× | 5.7% |   0.0222 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.6 | 18.2% | 0.533 | 0.2 |        9 | 50.0% |  50.0% | 2.2× | 14.3% |   0.2222 |
|       OK |    9 |   33.7 | 11.1% | 0.452 | 0.1 |        8 | 0.0% |   0.0% |    - | 14.3% |   0.1250 |
| DEGRADED |   11 |   88.1 | 9.1% | 0.253 | 0.1 |       10 | 100.0% |  50.0% | 5.0× | 0.0% |   0.2000 |
|      ALL |   31 |   45.1 | 12.9% | 0.410 | 0.1 |       27 | 50.0% |  40.0% | 2.7× | 9.1% |   0.1852 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.6 | 18.2% | 0.465 | 0.2 |        9 | 0.0% |      - |    - | 22.2% |   0.0000 |
|       OK |    9 |   33.7 | 11.1% | 0.419 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
| DEGRADED |   11 |   88.1 | 9.1% | 0.201 | 0.1 |       10 | 0.0% |      - |    - | 10.0% |   0.0000 |
|      ALL |   31 |   45.1 | 12.9% | 0.358 | 0.1 |       27 | 0.0% |      - |    - | 14.8% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.6 | 9.1% | 0.429 | 0.1 |        9 | 0.0% |      - |    - | 11.1% |   0.0000 |
|       OK |    9 |   33.7 | 11.1% | 0.404 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
| DEGRADED |   11 |   88.1 | 0.0% | 0.140 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   45.1 | 6.5% | 0.319 | 0.1 |       27 | 0.0% |      - |    - | 7.4% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available