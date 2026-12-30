# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-30 UTC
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
|       OK |   54 |   35.6 | 13.0% | 0.430 | 0.1 |       53 | 42.9% |  42.9% | 3.2× | 8.7% |   0.1321 |
| DEGRADED |  147 |  123.8 | 8.8% | 0.378 | 0.1 |      144 | 38.5% |  20.0% | 2.2× | 6.7% |   0.1736 |
|      ALL |  293 |   72.6 | 14.3% | 0.431 | 0.2 |      289 | 52.4% |  31.4% | 2.2× | 9.1% |   0.2422 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 10.9% | 0.496 | 0.1 |       92 | 40.0% |  30.8% | 2.8× | 7.6% |   0.1413 |
|       OK |   54 |   35.6 | 3.7% | 0.370 | 0.0 |       53 | 0.0% |      - |    - | 3.8% |   0.0000 |
| DEGRADED |  147 |  123.8 | 3.4% | 0.315 | 0.0 |      144 | 40.0% |  40.0% | 11.5× | 2.2% |   0.0347 |
|      ALL |  293 |   72.6 | 5.8% | 0.382 | 0.1 |      289 | 35.3% |  33.3% | 5.7× | 4.1% |   0.0623 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 9.8% | 0.392 | 0.1 |       92 | 11.1% |  20.0% | 2.0× | 9.2% |   0.0543 |
|       OK |   54 |   35.6 | 7.4% | 0.348 | 0.1 |       53 | 0.0% |      - |    - | 5.7% |   0.0000 |
| DEGRADED |  147 |  123.8 | 3.4% | 0.255 | 0.0 |      144 | 0.0% |   0.0% |    - | 3.5% |   0.0069 |
|      ALL |  293 |   72.6 | 6.1% | 0.315 | 0.1 |      289 | 5.9% |  16.7% | 2.8× | 5.7% |   0.0208 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    4 |    9.5 | 25.0% | 0.425 | 0.2 |        4 | 0.0% |      - |    - | 25.0% |   0.0000 |
|       OK |    5 |   27.5 | 0.0% | 0.444 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   19 |  179.4 | 0.0% | 0.271 | 0.0 |       16 |    - |   0.0% |    - | 0.0% |   0.0625 |
|      ALL |   28 |  128.0 | 3.6% | 0.324 | 0.0 |       24 | 0.0% |   0.0% |    - | 4.3% |   0.0417 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    4 |    9.5 | 0.0% | 0.356 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    5 |   27.5 | 0.0% | 0.393 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   19 |  179.4 | 0.0% | 0.175 | 0.0 |       16 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  128.0 | 0.0% | 0.240 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    4 |    9.5 | 25.0% | 0.415 | 0.2 |        4 | 0.0% |      - |    - | 25.0% |   0.0000 |
|       OK |    5 |   27.5 | 40.0% | 0.516 | 0.4 |        4 | 0.0% |      - |    - | 25.0% |   0.0000 |
| DEGRADED |   19 |  179.4 | 0.0% | 0.169 | 0.0 |       16 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  128.0 | 10.7% | 0.266 | 0.1 |       24 | 0.0% |      - |    - | 8.3% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available