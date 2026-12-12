# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-12 UTC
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
|       OK |   52 |   36.0 | 13.5% | 0.425 | 0.1 |       51 | 42.9% |  42.9% | 3.1× | 9.1% |   0.1373 |
| DEGRADED |  134 |  113.7 | 9.7% | 0.387 | 0.1 |      132 | 38.5% |  20.0% | 2.0× | 7.5% |   0.1894 |
|      ALL |  278 |   65.7 | 15.1% | 0.437 | 0.2 |      274 | 53.7% |  31.4% | 2.1× | 9.3% |   0.2555 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 10.9% | 0.496 | 0.1 |       91 | 40.0% |  30.8% | 2.8× | 7.7% |   0.1429 |
|       OK |   52 |   36.0 | 3.9% | 0.368 | 0.0 |       51 | 0.0% |      - |    - | 3.9% |   0.0000 |
| DEGRADED |  134 |  113.7 | 3.7% | 0.329 | 0.0 |      132 | 40.0% |  40.0% | 10.6× | 2.4% |   0.0379 |
|      ALL |  278 |   65.7 | 6.1% | 0.392 | 0.1 |      274 | 35.3% |  33.3% | 5.4× | 4.3% |   0.0657 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.5 | 9.8% | 0.392 | 0.1 |       91 | 12.5% |  20.0% | 2.3× | 8.1% |   0.0549 |
|       OK |   52 |   36.0 | 5.8% | 0.334 | 0.1 |       51 | 0.0% |      - |    - | 5.9% |   0.0000 |
| DEGRADED |  134 |  113.7 | 3.7% | 0.261 | 0.0 |      132 | 0.0% |   0.0% |    - | 3.8% |   0.0076 |
|      ALL |  278 |   65.7 | 6.1% | 0.318 | 0.1 |      274 | 6.2% |  16.7% | 2.9× | 5.6% |   0.0219 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.1 | 10.0% | 0.485 | 0.1 |        9 |    - |   0.0% |    - | 0.0% |   0.1111 |
|       OK |    9 |   32.4 | 0.0% | 0.373 | 0.0 |        8 |    - |   0.0% |    - | 0.0% |   0.1250 |
| DEGRADED |   12 |   87.8 | 0.0% | 0.198 | 0.0 |       10 |    - |   0.0% |    - | 0.0% |   0.1000 |
|      ALL |   31 |   47.0 | 3.2% | 0.342 | 0.0 |       27 |    - |   0.0% |    - | 0.0% |   0.1111 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.1 | 0.0% | 0.407 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    9 |   32.4 | 0.0% | 0.343 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   87.8 | 0.0% | 0.146 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   47.0 | 0.0% | 0.287 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.1 | 20.0% | 0.422 | 0.2 |        9 | 0.0% |      - |    - | 11.1% |   0.0000 |
|       OK |    9 |   32.4 | 11.1% | 0.312 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
| DEGRADED |   12 |   87.8 | 0.0% | 0.086 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   47.0 | 9.7% | 0.260 | 0.1 |       27 | 0.0% |      - |    - | 7.4% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available