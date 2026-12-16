# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-16 UTC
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
|       OK |   53 |   35.8 | 13.2% | 0.425 | 0.1 |       52 | 42.9% |  42.9% | 3.2× | 8.9% |   0.1346 |
| DEGRADED |  137 |  112.9 | 9.5% | 0.384 | 0.1 |      134 | 38.5% |  20.0% | 2.1× | 7.3% |   0.1866 |
|      ALL |  282 |   65.6 | 14.9% | 0.435 | 0.2 |      278 | 52.4% |  31.4% | 2.1× | 9.6% |   0.2518 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 10.9% | 0.496 | 0.1 |       92 | 40.0% |  30.8% | 2.8× | 7.6% |   0.1413 |
|       OK |   53 |   35.8 | 3.8% | 0.366 | 0.0 |       52 | 0.0% |      - |    - | 3.9% |   0.0000 |
| DEGRADED |  137 |  112.9 | 3.6% | 0.326 | 0.0 |      134 | 40.0% |  40.0% | 10.7× | 2.3% |   0.0373 |
|      ALL |  282 |   65.6 | 6.0% | 0.389 | 0.1 |      278 | 35.3% |  33.3% | 5.5× | 4.2% |   0.0647 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 9.8% | 0.392 | 0.1 |       92 | 11.1% |  20.0% | 2.0× | 9.2% |   0.0543 |
|       OK |   53 |   35.8 | 5.7% | 0.336 | 0.1 |       52 | 0.0% |      - |    - | 5.8% |   0.0000 |
| DEGRADED |  137 |  112.9 | 3.6% | 0.259 | 0.0 |      134 | 0.0% |   0.0% |    - | 3.8% |   0.0075 |
|      ALL |  282 |   65.6 | 6.0% | 0.317 | 0.1 |      278 | 5.9% |  16.7% | 2.7× | 5.9% |   0.0216 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    8 |   11.8 | 12.5% | 0.450 | 0.1 |        8 | 0.0% |   0.0% |    - | 14.3% |   0.1250 |
|       OK |    9 |   32.1 | 0.0% | 0.355 | 0.0 |        8 |    - |   0.0% |    - | 0.0% |   0.1250 |
| DEGRADED |   14 |   87.8 | 0.0% | 0.210 | 0.0 |       11 |    - |   0.0% |    - | 0.0% |   0.0909 |
|      ALL |   31 |   52.0 | 3.2% | 0.314 | 0.0 |       27 | 0.0% |   0.0% |    - | 4.2% |   0.1111 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    8 |   11.8 | 0.0% | 0.354 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    9 |   32.1 | 0.0% | 0.308 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   14 |   87.8 | 0.0% | 0.150 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   52.0 | 0.0% | 0.248 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    8 |   11.8 | 12.5% | 0.356 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
|       OK |    9 |   32.1 | 11.1% | 0.323 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
| DEGRADED |   14 |   87.8 | 0.0% | 0.096 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   52.0 | 6.5% | 0.229 | 0.1 |       27 | 0.0% |      - |    - | 7.4% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available