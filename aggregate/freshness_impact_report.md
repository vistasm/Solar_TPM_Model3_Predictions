# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-03 UTC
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
|       OK |   49 |   36.5 | 14.3% | 0.428 | 0.1 |       49 | 42.9% |  42.9% | 3.0× | 9.5% |   0.1429 |
| DEGRADED |  131 |  114.8 | 9.9% | 0.390 | 0.1 |      128 | 38.5% |  20.8% | 2.0× | 7.7% |   0.1875 |
|      ALL |  269 |   66.7 | 15.2% | 0.440 | 0.2 |      265 | 53.7% |  31.9% | 2.1× | 9.7% |   0.2604 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   89 |   12.6 | 11.2% | 0.500 | 0.1 |       88 | 40.0% |  30.8% | 2.7× | 8.0% |   0.1477 |
|       OK |   49 |   36.5 | 4.1% | 0.368 | 0.0 |       49 | 0.0% |      - |    - | 4.1% |   0.0000 |
| DEGRADED |  131 |  114.8 | 3.8% | 0.332 | 0.0 |      128 | 40.0% |  40.0% | 10.2× | 2.4% |   0.0391 |
|      ALL |  269 |   66.7 | 6.3% | 0.394 | 0.1 |      265 | 35.3% |  33.3% | 5.2× | 4.5% |   0.0679 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   89 |   12.6 | 9.0% | 0.391 | 0.1 |       88 | 12.5% |  20.0% | 2.2× | 8.4% |   0.0568 |
|       OK |   49 |   36.5 | 4.1% | 0.331 | 0.0 |       49 | 0.0% |      - |    - | 4.1% |   0.0000 |
| DEGRADED |  131 |  114.8 | 3.8% | 0.265 | 0.0 |      128 | 0.0% |   0.0% |    - | 3.9% |   0.0078 |
|      ALL |  269 |   66.7 | 5.6% | 0.319 | 0.1 |      265 | 6.7% |  16.7% | 2.9× | 5.4% |   0.0226 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   12.0 | 30.0% | 0.618 | 0.3 |        9 | 33.3% |  50.0% | 1.5× | 28.6% |   0.2222 |
|       OK |    8 |   34.7 | 25.0% | 0.502 | 0.2 |        8 | 50.0% |  50.0% | 2.0× | 16.7% |   0.2500 |
| DEGRADED |   13 |  117.6 | 7.7% | 0.299 | 0.1 |       10 | 100.0% |  50.0% | 5.0× | 0.0% |   0.2000 |
|      ALL |   31 |   62.2 | 19.4% | 0.455 | 0.2 |       27 | 50.0% |  50.0% | 2.2× | 14.3% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   12.0 | 30.0% | 0.563 | 0.3 |        9 | 0.0% |      - |    - | 33.3% |   0.0000 |
|       OK |    8 |   34.7 | 25.0% | 0.472 | 0.2 |        8 | 0.0% |      - |    - | 25.0% |   0.0000 |
| DEGRADED |   13 |  117.6 | 7.7% | 0.237 | 0.1 |       10 | 0.0% |      - |    - | 10.0% |   0.0000 |
|      ALL |   31 |   62.2 | 19.4% | 0.403 | 0.2 |       27 | 0.0% |      - |    - | 22.2% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   12.0 | 10.0% | 0.535 | 0.1 |        9 | 0.0% |      - |    - | 11.1% |   0.0000 |
|       OK |    8 |   34.7 | 0.0% | 0.413 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |  117.6 | 0.0% | 0.192 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   62.2 | 3.2% | 0.360 | 0.0 |       27 | 0.0% |      - |    - | 3.7% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available