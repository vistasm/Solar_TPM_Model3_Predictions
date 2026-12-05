# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-05 UTC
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
|    FRESH |   89 |   12.6 | 23.6% | 0.519 | 0.3 |       88 | 66.7% |  36.8% | 1.5× | 14.0% |   0.4318 |
|       OK |   50 |   36.2 | 14.0% | 0.433 | 0.1 |       49 | 42.9% |  42.9% | 3.0× | 9.5% |   0.1429 |
| DEGRADED |  132 |  114.3 | 9.8% | 0.389 | 0.1 |      130 | 38.5% |  20.8% | 2.1× | 7.5% |   0.1846 |
|      ALL |  271 |   66.5 | 15.1% | 0.440 | 0.2 |      267 | 53.7% |  31.9% | 2.1× | 9.6% |   0.2584 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   89 |   12.6 | 11.2% | 0.500 | 0.1 |       88 | 40.0% |  30.8% | 2.7× | 8.0% |   0.1477 |
|       OK |   50 |   36.2 | 4.0% | 0.374 | 0.0 |       49 | 0.0% |      - |    - | 4.1% |   0.0000 |
| DEGRADED |  132 |  114.3 | 3.8% | 0.331 | 0.0 |      130 | 40.0% |  40.0% | 10.4× | 2.4% |   0.0385 |
|      ALL |  271 |   66.5 | 6.3% | 0.395 | 0.1 |      267 | 35.3% |  33.3% | 5.2× | 4.4% |   0.0674 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   89 |   12.6 | 9.0% | 0.391 | 0.1 |       88 | 12.5% |  20.0% | 2.2× | 8.4% |   0.0568 |
|       OK |   50 |   36.2 | 6.0% | 0.343 | 0.1 |       49 | 0.0% |      - |    - | 4.1% |   0.0000 |
| DEGRADED |  132 |  114.3 | 3.8% | 0.264 | 0.0 |      130 | 0.0% |   0.0% |    - | 3.9% |   0.0077 |
|      ALL |  271 |   66.5 | 5.9% | 0.320 | 0.1 |      267 | 6.7% |  16.7% | 3.0× | 5.4% |   0.0225 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   12.0 | 30.0% | 0.618 | 0.3 |        9 | 33.3% |  50.0% | 1.5× | 28.6% |   0.2222 |
|       OK |    9 |   33.5 | 22.2% | 0.517 | 0.2 |        8 | 50.0% |  50.0% | 2.0× | 16.7% |   0.2500 |
| DEGRADED |   12 |   99.7 | 8.3% | 0.282 | 0.1 |       10 | 100.0% |  50.0% | 5.0× | 0.0% |   0.2000 |
|      ALL |   31 |   52.2 | 19.4% | 0.459 | 0.2 |       27 | 50.0% |  50.0% | 2.2× | 14.3% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   12.0 | 30.0% | 0.563 | 0.3 |        9 | 0.0% |      - |    - | 33.3% |   0.0000 |
|       OK |    9 |   33.5 | 22.2% | 0.495 | 0.2 |        8 | 0.0% |      - |    - | 25.0% |   0.0000 |
| DEGRADED |   12 |   99.7 | 8.3% | 0.234 | 0.1 |       10 | 0.0% |      - |    - | 10.0% |   0.0000 |
|      ALL |   31 |   52.2 | 19.4% | 0.416 | 0.2 |       27 | 0.0% |      - |    - | 22.2% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   12.0 | 10.0% | 0.535 | 0.1 |        9 | 0.0% |      - |    - | 11.1% |   0.0000 |
|       OK |    9 |   33.5 | 11.1% | 0.469 | 0.1 |        8 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   99.7 | 0.0% | 0.159 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   52.2 | 6.5% | 0.370 | 0.1 |       27 | 0.0% |      - |    - | 3.7% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available