# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-15 UTC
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
|    FRESH |   92 |   12.5 | 23.9% | 0.517 | 0.3 |       91 | 66.7% |  36.8% | 1.6× | 13.2% |   0.4176 |
|       OK |   53 |   35.8 | 13.2% | 0.425 | 0.1 |       52 | 42.9% |  42.9% | 3.2× | 8.9% |   0.1346 |
| DEGRADED |  136 |  113.0 | 9.6% | 0.385 | 0.1 |      134 | 38.5% |  20.0% | 2.1× | 7.3% |   0.1866 |
|      ALL |  281 |   65.5 | 14.9% | 0.436 | 0.2 |      277 | 53.7% |  31.4% | 2.1× | 9.2% |   0.2527 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 10.9% | 0.496 | 0.1 |       91 | 40.0% |  30.8% | 2.8× | 7.7% |   0.1429 |
|       OK |   53 |   35.8 | 3.8% | 0.366 | 0.0 |       52 | 0.0% |      - |    - | 3.9% |   0.0000 |
| DEGRADED |  136 |  113.0 | 3.7% | 0.327 | 0.0 |      134 | 40.0% |  40.0% | 10.7× | 2.3% |   0.0373 |
|      ALL |  281 |   65.5 | 6.0% | 0.390 | 0.1 |      277 | 35.3% |  33.3% | 5.4× | 4.2% |   0.0650 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 9.8% | 0.392 | 0.1 |       91 | 12.5% |  20.0% | 2.3× | 8.1% |   0.0549 |
|       OK |   53 |   35.8 | 5.7% | 0.336 | 0.1 |       52 | 0.0% |      - |    - | 5.8% |   0.0000 |
| DEGRADED |  136 |  113.0 | 3.7% | 0.260 | 0.0 |      134 | 0.0% |   0.0% |    - | 3.8% |   0.0075 |
|      ALL |  281 |   65.5 | 6.0% | 0.317 | 0.1 |      277 | 6.2% |  16.7% | 2.9× | 5.5% |   0.0217 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.4 | 11.1% | 0.469 | 0.1 |        8 |    - |   0.0% |    - | 0.0% |   0.1250 |
|       OK |    9 |   32.1 | 0.0% | 0.355 | 0.0 |        8 |    - |   0.0% |    - | 0.0% |   0.1250 |
| DEGRADED |   13 |   86.8 | 0.0% | 0.203 | 0.0 |       11 |    - |   0.0% |    - | 0.0% |   0.0909 |
|      ALL |   31 |   49.0 | 3.2% | 0.325 | 0.0 |       27 |    - |   0.0% |    - | 0.0% |   0.1111 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.4 | 0.0% | 0.375 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    9 |   32.1 | 0.0% | 0.308 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |   86.8 | 0.0% | 0.148 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   49.0 | 0.0% | 0.260 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    9 |   11.4 | 22.2% | 0.425 | 0.2 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
|       OK |    9 |   32.1 | 11.1% | 0.323 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
| DEGRADED |   13 |   86.8 | 0.0% | 0.090 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   49.0 | 9.7% | 0.255 | 0.1 |       27 | 0.0% |      - |    - | 7.4% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available