# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-19 UTC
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
| DEGRADED |  140 |  113.7 | 9.3% | 0.382 | 0.1 |      136 | 38.5% |  20.0% | 2.1× | 7.2% |   0.1838 |
|      ALL |  285 |   66.5 | 14.7% | 0.433 | 0.2 |      281 | 52.4% |  31.4% | 2.1× | 9.5% |   0.2491 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 10.9% | 0.496 | 0.1 |       92 | 40.0% |  30.8% | 2.8× | 7.6% |   0.1413 |
|       OK |   53 |   35.8 | 3.8% | 0.366 | 0.0 |       53 | 0.0% |      - |    - | 3.8% |   0.0000 |
| DEGRADED |  140 |  113.7 | 3.6% | 0.322 | 0.0 |      136 | 40.0% |  40.0% | 10.9× | 2.3% |   0.0368 |
|      ALL |  285 |   66.5 | 6.0% | 0.386 | 0.1 |      281 | 35.3% |  33.3% | 5.5× | 4.2% |   0.0641 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 9.8% | 0.392 | 0.1 |       92 | 11.1% |  20.0% | 2.0× | 9.2% |   0.0543 |
|       OK |   53 |   35.8 | 5.7% | 0.336 | 0.1 |       53 | 0.0% |      - |    - | 5.7% |   0.0000 |
| DEGRADED |  140 |  113.7 | 3.6% | 0.255 | 0.0 |      136 | 0.0% |   0.0% |    - | 3.7% |   0.0074 |
|      ALL |  285 |   66.5 | 6.0% | 0.314 | 0.1 |      281 | 5.9% |  16.7% | 2.8× | 5.8% |   0.0214 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   12.2 | 16.7% | 0.406 | 0.2 |        6 | 0.0% |      - |    - | 16.7% |   0.0000 |
|       OK |    8 |   32.1 | 0.0% | 0.356 | 0.0 |        8 |    - |   0.0% |    - | 0.0% |   0.1250 |
| DEGRADED |   17 |   98.6 | 0.0% | 0.221 | 0.0 |       13 |    - |   0.0% |    - | 0.0% |   0.0769 |
|      ALL |   31 |   64.7 | 3.2% | 0.292 | 0.0 |       27 | 0.0% |   0.0% |    - | 4.0% |   0.0741 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   12.2 | 0.0% | 0.363 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.1 | 0.0% | 0.301 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   17 |   98.6 | 0.0% | 0.145 | 0.0 |       13 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   64.7 | 0.0% | 0.227 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   12.2 | 16.7% | 0.408 | 0.2 |        6 | 0.0% |      - |    - | 16.7% |   0.0000 |
|       OK |    8 |   32.1 | 12.5% | 0.341 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
| DEGRADED |   17 |   98.6 | 0.0% | 0.093 | 0.0 |       13 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   64.7 | 6.5% | 0.218 | 0.1 |       27 | 0.0% |      - |    - | 7.4% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available