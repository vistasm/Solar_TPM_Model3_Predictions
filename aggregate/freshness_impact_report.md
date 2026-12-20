# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-20 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (63.6%) is 25.2% HIGHER than DEGRADED (38.5%) — fresher data is helping
🟢 **X+**: FRESH precision (11.1%) is 11.1% HIGHER than DEGRADED (0.0%) — fresher data is helping

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 23.9% | 0.517 | 0.3 |       92 | 63.6% |  36.8% | 1.5× | 14.8% |   0.4130 |
|       OK |   53 |   35.8 | 13.2% | 0.425 | 0.1 |       53 | 42.9% |  42.9% | 3.2× | 8.7% |   0.1321 |
| DEGRADED |  141 |  114.3 | 9.2% | 0.380 | 0.1 |      137 | 38.5% |  20.0% | 2.1× | 7.1% |   0.1825 |
|      ALL |  286 |   67.0 | 14.7% | 0.432 | 0.2 |      282 | 52.4% |  31.4% | 2.1× | 9.4% |   0.2482 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 10.9% | 0.496 | 0.1 |       92 | 40.0% |  30.8% | 2.8× | 7.6% |   0.1413 |
|       OK |   53 |   35.8 | 3.8% | 0.366 | 0.0 |       53 | 0.0% |      - |    - | 3.8% |   0.0000 |
| DEGRADED |  141 |  114.3 | 3.5% | 0.320 | 0.0 |      137 | 40.0% |  40.0% | 11.0× | 2.3% |   0.0365 |
|      ALL |  286 |   67.0 | 5.9% | 0.385 | 0.1 |      282 | 35.3% |  33.3% | 5.5× | 4.2% |   0.0638 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 9.8% | 0.392 | 0.1 |       92 | 11.1% |  20.0% | 2.0× | 9.2% |   0.0543 |
|       OK |   53 |   35.8 | 5.7% | 0.336 | 0.1 |       53 | 0.0% |      - |    - | 5.7% |   0.0000 |
| DEGRADED |  141 |  114.3 | 3.5% | 0.254 | 0.0 |      137 | 0.0% |   0.0% |    - | 3.7% |   0.0073 |
|      ALL |  286 |   67.0 | 5.9% | 0.313 | 0.1 |      282 | 5.9% |  16.7% | 2.8× | 5.8% |   0.0213 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   12.2 | 16.7% | 0.406 | 0.2 |        6 | 0.0% |      - |    - | 16.7% |   0.0000 |
|       OK |    7 |   33.0 | 0.0% | 0.339 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   18 |  104.0 | 0.0% | 0.216 | 0.0 |       14 |    - |   0.0% |    - | 0.0% |   0.0714 |
|      ALL |   31 |   70.2 | 3.2% | 0.281 | 0.0 |       27 | 0.0% |   0.0% |    - | 3.9% |   0.0370 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   12.2 | 0.0% | 0.363 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   33.0 | 0.0% | 0.298 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   18 |  104.0 | 0.0% | 0.142 | 0.0 |       14 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   70.2 | 0.0% | 0.220 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   12.2 | 16.7% | 0.408 | 0.2 |        6 | 0.0% |      - |    - | 16.7% |   0.0000 |
|       OK |    7 |   33.0 | 14.3% | 0.350 | 0.1 |        7 | 0.0% |      - |    - | 14.3% |   0.0000 |
| DEGRADED |   18 |  104.0 | 0.0% | 0.091 | 0.0 |       14 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   70.2 | 6.5% | 0.211 | 0.1 |       27 | 0.0% |      - |    - | 7.4% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available