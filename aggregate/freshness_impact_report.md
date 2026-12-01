# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-01 UTC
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
|    FRESH |   88 |   12.6 | 23.9% | 0.521 | 0.3 |       88 | 66.7% |  36.8% | 1.5× | 14.0% |   0.4318 |
|       OK |   49 |   36.5 | 14.3% | 0.428 | 0.1 |       47 | 42.9% |  42.9% | 2.9× | 10.0% |   0.1489 |
| DEGRADED |  130 |  114.9 | 10.0% | 0.392 | 0.1 |      128 | 38.5% |  20.8% | 2.0× | 7.7% |   0.1875 |
|      ALL |  267 |   66.8 | 15.4% | 0.441 | 0.2 |      263 | 53.7% |  31.9% | 2.0× | 9.8% |   0.2624 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   88 |   12.6 | 11.4% | 0.503 | 0.1 |       88 | 40.0% |  30.8% | 2.7× | 8.0% |   0.1477 |
|       OK |   49 |   36.5 | 4.1% | 0.368 | 0.0 |       47 | 0.0% |      - |    - | 4.3% |   0.0000 |
| DEGRADED |  130 |  114.9 | 3.9% | 0.334 | 0.0 |      128 | 40.0% |  40.0% | 10.2× | 2.4% |   0.0391 |
|      ALL |  267 |   66.8 | 6.4% | 0.396 | 0.1 |      263 | 35.3% |  33.3% | 5.2× | 4.5% |   0.0684 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   88 |   12.6 | 9.1% | 0.390 | 0.1 |       88 | 12.5% |  20.0% | 2.2× | 8.4% |   0.0568 |
|       OK |   49 |   36.5 | 4.1% | 0.331 | 0.0 |       47 | 0.0% |      - |    - | 4.3% |   0.0000 |
| DEGRADED |  130 |  114.9 | 3.9% | 0.266 | 0.0 |      128 | 0.0% |   0.0% |    - | 3.9% |   0.0078 |
|      ALL |  267 |   66.8 | 5.6% | 0.319 | 0.1 |      263 | 6.7% |  16.7% | 2.9× | 5.5% |   0.0228 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.7 | 33.3% | 0.649 | 0.3 |        9 | 33.3% |  50.0% | 1.5× | 28.6% |   0.2222 |
|       OK |    8 |   34.7 | 25.0% | 0.502 | 0.2 |        6 | 50.0% |  50.0% | 1.5× | 25.0% |   0.3333 |
| DEGRADED |   14 |  122.0 | 7.1% | 0.288 | 0.1 |       12 | 100.0% |  50.0% | 6.0× | 0.0% |   0.1667 |
|      ALL |   31 |   67.5 | 19.4% | 0.448 | 0.2 |       27 | 50.0% |  50.0% | 2.2× | 14.3% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.7 | 33.3% | 0.599 | 0.3 |        9 | 0.0% |      - |    - | 33.3% |   0.0000 |
|       OK |    8 |   34.7 | 25.0% | 0.472 | 0.2 |        6 | 0.0% |      - |    - | 33.3% |   0.0000 |
| DEGRADED |   14 |  122.0 | 7.1% | 0.221 | 0.1 |       12 | 0.0% |      - |    - | 8.3% |   0.0000 |
|      ALL |   31 |   67.5 | 19.4% | 0.395 | 0.2 |       27 | 0.0% |      - |    - | 22.2% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.7 | 11.1% | 0.543 | 0.1 |        9 | 0.0% |      - |    - | 11.1% |   0.0000 |
|       OK |    8 |   34.7 | 0.0% | 0.413 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   14 |  122.0 | 0.0% | 0.180 | 0.0 |       12 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   67.5 | 3.2% | 0.345 | 0.0 |       27 | 0.0% |      - |    - | 3.7% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available