# Run 2026-12-01_383a5e2a568e

- **data_as_of:** 2026-12-01 (the panel's last completed session, not today)
- **signal_version:** `383a5e2a568e` (price-only v4 composite)
- **universe funnel:** 5799 scorable → 2641 after price/liquidity floors → 529 after the volatility gate
- **watchlist:** 28 names (9 entered, 19 held, 9 exited)

## BUY candidates

| rank | ticker | score | price | %52w high | max DD 12m | why it ranks |
|---|---|---|---|---|---|---|
| 9 | **MPWR** | +2.948 | 1315.85 | 0.779 | -0.330 | shallow 12m drawdown (+0.91); liquid (+0.66); near its 52-week high (+0.57); persistently above its 200-day average (+0.31) |
| 10 | **ASX** | +2.943 | 33.27 | 0.699 | -0.448 | shallow 12m drawdown (+0.59); healthy 3-year trend (+0.57); liquid (+0.52); 3-year move overextended (-0.48) |
| 12 | **HPE** | +2.885 | 44.65 | 0.608 | -0.453 | liquid (+0.66); shallow 12m drawdown (+0.58); healthy 3-year trend (+0.57); 12-month momentum (skipping last month) (+0.39) |
| 16 | **TNGX** | +2.689 | 26.17 | 0.795 | -0.366 | shallow 12m drawdown (+0.84); near its 52-week high (+0.64); healthy 3-year trend (+0.57); return skew (-0.56) |
| 17 | **AYA** | +2.688 | 22.03 | 0.725 | -0.428 | shallow 12m drawdown (+0.66); healthy 3-year trend (+0.57); near its 52-week high (+0.47); persistently above its 200-day average (+0.46) |
| 19 | **ATEX** | +2.643 | 95.98 | 0.887 | -0.377 | shallow 12m drawdown (+0.81); near its 52-week high (+0.74); healthy 3-year trend (+0.57); 12-month momentum (skipping last month) (+0.48) |
| 21 | **LSCC** | +2.542 | 114.41 | 0.737 | -0.401 | shallow 12m drawdown (+0.75); near its 52-week high (+0.49); liquid (+0.49); persistently above its 200-day average (+0.34) |
| 23 | **XNCR** | +2.503 | 39.98 | 1.000 | -0.426 | near its 52-week high (+0.97); shallow 12m drawdown (+0.68); 12-month momentum (skipping last month) (+0.36); persistently above its 200-day average (+0.34) |
| 24 | **ADPT** | +2.461 | 30.89 | 1.000 | -0.355 | near its 52-week high (+0.97); shallow 12m drawdown (+0.86); 3-year move overextended (-0.63); healthy 3-year trend (+0.57) |

## SELL / EXIT signals

| ticker | reason | detail | rank prev → now |
|---|---|---|---|
| **TER** | `RANK_DECAY` | rank 52 past the carry buffer of 50 | 5 → 52 |
| **AMD** | `TREND_BREAK` | price -1.9% vs its 200-day average, having been above it at the previous run | 3 → 1 |
| **SMTC** | `TREND_BREAK` | price -19.5% vs its 200-day average, having been above it at the previous run | 15 → 70 |
| **MU** | `TREND_BREAK` | price -11.5% vs its 200-day average, having been above it at the previous run | 12 → 46 |
| **LITE** | `TREND_BREAK` | price -32.4% vs its 200-day average, having been above it at the previous run | 14 → 95 |
| **TWLO** | `TREND_BREAK` | price -4.8% vs its 200-day average, having been above it at the previous run | 29 → 32 |
| **FORM** | `RANK_DECAY` | rank 103 past the carry buffer of 50 | 49 → 103 |
| **LRCX** | `RANK_DECAY` | rank 81 past the carry buffer of 50 | 41 → 81 |
| **COHU** | `TREND_BREAK` | price -14.7% vs its 200-day average, having been above it at the previous run | 22 → 63 |

## Held

| rank | ticker | rank change | runs held | score |
|---|---|---|---|---|
| 2 | **NET** | +6 | 3 | +3.304 |
| 3 | **MRNA** | +7 | 3 | +3.300 |
| 4 | **VSAT** | +14 | 3 | +3.109 |
| 5 | **RLAY** | +4 | 3 | +3.086 |
| 6 | **ZETA** | +29 | 3 | +3.070 |
| 7 | **P** | -5 | 3 | +3.017 |
| 8 | **ENTG** | +3 | 2 | +2.967 |
| 11 | **OKTA** | +6 | 2 | +2.901 |
| 13 | **PBF** | -12 | 3 | +2.843 |
| 14 | **FIGS** | +6 | 2 | +2.770 |
| 15 | **SYRE** | +1 | 3 | +2.763 |
| 18 | **RNG** | -11 | 3 | +2.647 |
| 20 | **TXG** | -16 | 3 | +2.600 |
| 22 | **RXO** | -1 | 2 | +2.536 |
| 25 | **RVMD** | -1 | 2 | +2.382 |
| 30 | **VSXY** | -5 | 2 | +2.321 |
| 38 | **MTSI** | -32 | 3 | +2.188 |
| 43 | **TWST** | -24 | 2 | +2.127 |
| 45 | **SANM** | -32 | 3 | +2.078 |

## Diagnostics

```json
{
  "coverage": {
    "tickers_in_panel": 6886,
    "scorable": 5799,
    "short_history": 1087,
    "min_sessions": 273,
    "have_3y_for_mom36": 5027
  },
  "pct_of_52w_high_vs_max_dd_12m": {
    "n": 5799,
    "pearson": 0.9394,
    "spearman": 0.9005,
    "note": "both carry weight 1.0 in PRICE_W. Reported, not acted on: collapsing a factor would change the signal, which CLOUD-RULES.md \u00a75 forbids a session from doing to improve a result."
  },
  "corporate_actions_in_panel": 60861,
  "feed": {
    "feed": "yahoo_chart",
    "requested": 7105,
    "attempted": 7105,
    "status_counts": {
      "ok": 7105
    },
    "wall_seconds": 117.1,
    "requests_per_second": 60.7,
    "stopped_early": false
  }
}
```

## What this is not

No probability appears above, and none can: an isotonic calibrator fitted on one regime
carried Brier 0.120 into another where it scored 0.189. No performance figure appears
either. The published +37.8%/yr against +14.6% rests on roughly 7 effective annual
observations (t ~ 2.64) over a survivor-only universe, and is not an expected return.

The signal is a **loser-filter**: conditional on the volatility cohort, trend quality
barely moves the up-tail (18.7% → 21.9%) and roughly halves the down-tail
(48.3% → 23.4%). It ranks and it refuses. The owner decides.