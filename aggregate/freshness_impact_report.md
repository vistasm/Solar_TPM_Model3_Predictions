# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-25 UTC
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
| DEGRADED |  143 |  116.8 | 9.1% | 0.378 | 0.1 |      141 | 38.5% |  20.0% | 2.2× | 6.9% |   0.1773 |
|      ALL |  288 |   68.6 | 14.6% | 0.431 | 0.2 |      286 | 52.4% |  31.4% | 2.1× | 9.3% |   0.2448 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 10.9% | 0.496 | 0.1 |       92 | 40.0% |  30.8% | 2.8× | 7.6% |   0.1413 |
|       OK |   53 |   35.8 | 3.8% | 0.366 | 0.0 |       53 | 0.0% |      - |    - | 3.8% |   0.0000 |
| DEGRADED |  143 |  116.8 | 3.5% | 0.318 | 0.0 |      141 | 40.0% |  40.0% | 11.3× | 2.2% |   0.0355 |
|      ALL |  288 |   68.6 | 5.9% | 0.384 | 0.1 |      286 | 35.3% |  33.3% | 5.6× | 4.1% |   0.0629 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 9.8% | 0.392 | 0.1 |       92 | 11.1% |  20.0% | 2.0× | 9.2% |   0.0543 |
|       OK |   53 |   35.8 | 5.7% | 0.336 | 0.1 |       53 | 0.0% |      - |    - | 5.7% |   0.0000 |
| DEGRADED |  143 |  116.8 | 3.5% | 0.252 | 0.0 |      141 | 0.0% |   0.0% |    - | 3.6% |   0.0071 |
|      ALL |  288 |   68.6 | 5.9% | 0.312 | 0.1 |      286 | 5.9% |  16.7% | 2.8× | 5.7% |   0.0210 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   11.5 | 20.0% | 0.374 | 0.2 |        5 | 0.0% |      - |    - | 20.0% |   0.0000 |
|       OK |    6 |   31.9 | 0.0% | 0.362 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   17 |  129.2 | 0.0% | 0.235 | 0.0 |       15 |    - |   0.0% |    - | 0.0% |   0.0667 |
|      ALL |   28 |   87.3 | 3.6% | 0.287 | 0.0 |       26 | 0.0% |   0.0% |    - | 4.0% |   0.0385 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   11.5 | 0.0% | 0.302 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    6 |   31.9 | 0.0% | 0.315 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   17 |  129.2 | 0.0% | 0.156 | 0.0 |       15 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |   87.3 | 0.0% | 0.216 | 0.0 |       26 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   11.5 | 20.0% | 0.341 | 0.2 |        5 | 0.0% |      - |    - | 20.0% |   0.0000 |
|       OK |    6 |   31.9 | 16.7% | 0.392 | 0.2 |        6 | 0.0% |      - |    - | 16.7% |   0.0000 |
| DEGRADED |   17 |  129.2 | 0.0% | 0.105 | 0.0 |       15 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |   87.3 | 7.1% | 0.209 | 0.1 |       26 | 0.0% |      - |    - | 7.7% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available