# Sports Forecast Lab — Applied forecasting and evaluation

**Status:** Local v1.2.0-alpha.8 development evidence recovered, December 15, 2026. Public source and independent reproduction pending.

## Engineering approach

A multi-sport research system designed to capture timestamped inputs, preserve versioned pregame forecasts, compare statistical models with baselines and evaluate predictions through historical replay. The research workflow separates issuance from settlement and records source provenance.

```mermaid
flowchart LR
 A[Timestamped inputs] --> B[Event identity and features]
 B --> C[Baseline and challenger models]
 C --> D[Versioned forecasts]
 E[Observed outcomes] --> F[Settlement and evaluation]
 D --> F
 F --> G[Historical replay and research]
```

## Recovered execution evidence

| Check | Recorded result |
|---|---|
| Runtime | 1.2.0-alpha.8 |
| Environment | Windows, Python 3.13, NumPy 2.3.5, SQLite 3.45.3 |
| Local verification | 194 tests passed in 12.588 seconds |
| NHL research capture | 11 scheduled, 11 matched, 11 forecasts issued, no reported capture issues |
| NHL settlement at time of capture | 0 settled; no outcome metrics available |

The terminal report documents a local run. These checks were not independently rerun for this portfolio. Forecast coverage is not predictive accuracy, and no profitability claim is made.

## Independent archive verification

On December 19, 2026, an original v1.2.0-alpha.1 source archive was recovered and tested in an isolated Linux environment (Python 3.13.5, NumPy 2.3.5). The full unittest suite passed **146/146 tests in 6.291 seconds**. This is a reproduced baseline, not a verification of alpha.8 or later. An alpha.12 patch bundle was also recovered; its alternative upgrade patches require alpha.8, .9, .10 or .11 and do not apply directly to alpha.1. Latest checkout and source migration remain pending.

## Next evidence

Recover the canonical local Git history, rerun the verification suite, preserve sanitized test reports and publish a reproducible synthetic-data or licensed-data benchmark. Use chronological splits, baseline comparisons, calibration and leakage checks. Research and simulated evaluation only.

[Portfolio](../README.md)
