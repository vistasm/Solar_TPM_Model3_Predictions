# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2027-01-02 UTC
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
|    FRESH |   95 |   12.3 | 23.2% | 0.510 | 0.3 |       92 | 63.6% |  36.8% | 1.5× | 14.8% |   0.4130 |
|       OK |   54 |   35.6 | 13.0% | 0.430 | 0.1 |       53 | 42.9% |  42.9% | 3.2× | 8.7% |   0.1321 |
| DEGRADED |  147 |  123.8 | 8.8% | 0.378 | 0.1 |      147 | 38.5% |  20.0% | 2.3× | 6.6% |   0.1701 |
|      ALL |  296 |   71.9 | 14.2% | 0.430 | 0.2 |      292 | 52.4% |  31.4% | 2.2× | 9.0% |   0.2397 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.3 | 10.5% | 0.488 | 0.1 |       92 | 40.0% |  30.8% | 2.8× | 7.6% |   0.1413 |
|       OK |   54 |   35.6 | 3.7% | 0.370 | 0.0 |       53 | 0.0% |      - |    - | 3.8% |   0.0000 |
| DEGRADED |  147 |  123.8 | 3.4% | 0.315 | 0.0 |      147 | 40.0% |  40.0% | 11.8× | 2.1% |   0.0340 |
|      ALL |  296 |   71.9 | 5.7% | 0.381 | 0.1 |      292 | 35.3% |  33.3% | 5.7× | 4.0% |   0.0616 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   95 |   12.3 | 9.5% | 0.388 | 0.1 |       92 | 11.1% |  20.0% | 2.0× | 9.2% |   0.0543 |
|       OK |   54 |   35.6 | 7.4% | 0.348 | 0.1 |       53 | 0.0% |      - |    - | 5.7% |   0.0000 |
| DEGRADED |  147 |  123.8 | 3.4% | 0.255 | 0.0 |      147 | 0.0% |   0.0% |    - | 3.4% |   0.0068 |
|      ALL |  296 |   71.9 | 6.1% | 0.315 | 0.1 |      292 | 5.9% |  16.7% | 2.9× | 5.6% |   0.0205 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    7 |    8.4 | 14.3% | 0.367 | 0.1 |        4 | 0.0% |      - |    - | 25.0% |   0.0000 |
|       OK |    5 |   27.5 | 0.0% | 0.444 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   16 |  197.5 | 0.0% | 0.277 | 0.0 |       16 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  119.9 | 3.6% | 0.329 | 0.0 |       24 | 0.0% |      - |    - | 4.2% |   0.0000 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    7 |    8.4 | 0.0% | 0.300 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    5 |   27.5 | 0.0% | 0.393 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   16 |  197.5 | 0.0% | 0.173 | 0.0 |       16 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  119.9 | 0.0% | 0.244 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    7 |    8.4 | 14.3% | 0.362 | 0.1 |        4 | 0.0% |      - |    - | 25.0% |   0.0000 |
|       OK |    5 |   27.5 | 40.0% | 0.516 | 0.4 |        4 | 0.0% |      - |    - | 25.0% |   0.0000 |
| DEGRADED |   16 |  197.5 | 0.0% | 0.179 | 0.0 |       16 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  119.9 | 10.7% | 0.285 | 0.1 |       24 | 0.0% |      - |    - | 8.3% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available