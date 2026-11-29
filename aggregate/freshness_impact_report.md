# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-11-29 UTC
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
|    FRESH |   88 |   12.6 | 23.9% | 0.521 | 0.3 |       87 | 66.7% |  36.8% | 1.5× | 14.3% |   0.4368 |
|       OK |   49 |   36.5 | 14.3% | 0.428 | 0.1 |       47 | 42.9% |  42.9% | 2.9× | 10.0% |   0.1489 |
| DEGRADED |  128 |  115.6 | 10.2% | 0.394 | 0.1 |      127 | 38.5% |  20.8% | 2.0× | 7.8% |   0.1890 |
|      ALL |  265 |   66.8 | 15.5% | 0.442 | 0.2 |      261 | 53.7% |  31.9% | 2.0× | 9.9% |   0.2644 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   88 |   12.6 | 11.4% | 0.503 | 0.1 |       87 | 40.0% |  30.8% | 2.7× | 8.1% |   0.1494 |
|       OK |   49 |   36.5 | 4.1% | 0.368 | 0.0 |       47 | 0.0% |      - |    - | 4.3% |   0.0000 |
| DEGRADED |  128 |  115.6 | 3.9% | 0.336 | 0.0 |      127 | 40.0% |  40.0% | 10.2× | 2.5% |   0.0394 |
|      ALL |  265 |   66.8 | 6.4% | 0.397 | 0.1 |      261 | 35.3% |  33.3% | 5.1× | 4.5% |   0.0690 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   88 |   12.6 | 9.1% | 0.390 | 0.1 |       87 | 12.5% |  20.0% | 2.2× | 8.5% |   0.0575 |
|       OK |   49 |   36.5 | 4.1% | 0.331 | 0.0 |       47 | 0.0% |      - |    - | 4.3% |   0.0000 |
| DEGRADED |  128 |  115.6 | 3.9% | 0.268 | 0.0 |      127 | 0.0% |   0.0% |    - | 4.0% |   0.0079 |
|      ALL |  265 |   66.8 | 5.7% | 0.320 | 0.1 |      261 | 6.7% |  16.7% | 2.9× | 5.5% |   0.0230 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.7 | 33.3% | 0.649 | 0.3 |        8 | 33.3% |  50.0% | 1.3× | 33.3% |   0.2500 |
|       OK |    8 |   34.7 | 25.0% | 0.502 | 0.2 |        6 | 50.0% |  50.0% | 1.5× | 25.0% |   0.3333 |
| DEGRADED |   14 |  126.5 | 7.1% | 0.268 | 0.1 |       13 | 100.0% |  50.0% | 6.5× | 0.0% |   0.1538 |
|      ALL |   31 |   69.5 | 19.4% | 0.439 | 0.2 |       27 | 50.0% |  50.0% | 2.2× | 14.3% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.7 | 33.3% | 0.599 | 0.3 |        8 | 0.0% |      - |    - | 37.5% |   0.0000 |
|       OK |    8 |   34.7 | 25.0% | 0.472 | 0.2 |        6 | 0.0% |      - |    - | 33.3% |   0.0000 |
| DEGRADED |   14 |  126.5 | 7.1% | 0.196 | 0.1 |       13 | 0.0% |      - |    - | 7.7% |   0.0000 |
|      ALL |   31 |   69.5 | 19.4% | 0.384 | 0.2 |       27 | 0.0% |      - |    - | 22.2% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.7 | 11.1% | 0.543 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
|       OK |    8 |   34.7 | 0.0% | 0.413 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   14 |  126.5 | 0.0% | 0.180 | 0.0 |       13 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   69.5 | 3.2% | 0.345 | 0.0 |       27 | 0.0% |      - |    - | 3.7% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available