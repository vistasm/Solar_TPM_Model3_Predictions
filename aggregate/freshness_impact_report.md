# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-09 UTC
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
|    FRESH |   91 |   12.5 | 23.1% | 0.514 | 0.3 |       89 | 66.7% |  36.8% | 1.6× | 13.7% |   0.4270 |
|       OK |   51 |   36.2 | 13.7% | 0.429 | 0.1 |       50 | 42.9% |  42.9% | 3.1× | 9.3% |   0.1400 |
| DEGRADED |  133 |  113.9 | 9.8% | 0.388 | 0.1 |      132 | 38.5% |  20.0% | 2.0× | 7.5% |   0.1894 |
|      ALL |  275 |   66.0 | 14.9% | 0.437 | 0.2 |      271 | 53.7% |  31.4% | 2.1× | 9.4% |   0.2583 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.5 | 11.0% | 0.494 | 0.1 |       89 | 40.0% |  30.8% | 2.7× | 7.9% |   0.1461 |
|       OK |   51 |   36.2 | 3.9% | 0.371 | 0.0 |       50 | 0.0% |      - |    - | 4.0% |   0.0000 |
| DEGRADED |  133 |  113.9 | 3.8% | 0.331 | 0.0 |      132 | 40.0% |  40.0% | 10.6× | 2.4% |   0.0379 |
|      ALL |  275 |   66.0 | 6.2% | 0.392 | 0.1 |      271 | 35.3% |  33.3% | 5.3× | 4.3% |   0.0664 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.5 | 8.8% | 0.385 | 0.1 |       89 | 12.5% |  20.0% | 2.2× | 8.3% |   0.0562 |
|       OK |   51 |   36.2 | 5.9% | 0.339 | 0.1 |       50 | 0.0% |      - |    - | 6.0% |   0.0000 |
| DEGRADED |  133 |  113.9 | 3.8% | 0.262 | 0.0 |      132 | 0.0% |   0.0% |    - | 3.8% |   0.0076 |
|      ALL |  275 |   66.0 | 5.8% | 0.317 | 0.1 |      271 | 6.2% |  16.7% | 2.8× | 5.7% |   0.0221 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.7 | 10.0% | 0.499 | 0.1 |        8 | 0.0% |   0.0% |    - | 14.3% |   0.1250 |
|       OK |    9 |   33.7 | 11.1% | 0.452 | 0.1 |        8 | 0.0% |   0.0% |    - | 14.3% |   0.1250 |
| DEGRADED |   12 |   85.8 | 8.3% | 0.250 | 0.1 |       11 | 100.0% |  50.0% | 5.5× | 0.0% |   0.1818 |
|      ALL |   31 |   46.7 | 9.7% | 0.389 | 0.1 |       27 | 33.3% |  25.0% | 2.2× | 8.7% |   0.1481 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.7 | 10.0% | 0.424 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
|       OK |    9 |   33.7 | 11.1% | 0.419 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
| DEGRADED |   12 |   85.8 | 8.3% | 0.203 | 0.1 |       11 | 0.0% |      - |    - | 9.1% |   0.0000 |
|      ALL |   31 |   46.7 | 9.7% | 0.337 | 0.1 |       27 | 0.0% |      - |    - | 11.1% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.7 | 10.0% | 0.403 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
|       OK |    9 |   33.7 | 11.1% | 0.404 | 0.1 |        8 | 0.0% |      - |    - | 12.5% |   0.0000 |
| DEGRADED |   12 |   85.8 | 0.0% | 0.137 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   46.7 | 6.5% | 0.301 | 0.1 |       27 | 0.0% |      - |    - | 7.4% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available