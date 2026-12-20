# Sports Forecast Lab — Applied forecasting and evaluation

**Status:** v1.2.0-alpha.12 recovered into a private canonical repository, December 19, 2026. All eight original development commits preserved, ending at `d843791`. Public source release remains pending; the migrated version has passed cross-platform offline CI.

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

On December 19, 2026, an original v1.2.0-alpha.1 source archive was recovered and tested in an isolated Linux environment (Python 3.13.5, NumPy 2.3.5). The full unittest suite passed **146/146 tests in 6.291 seconds**. This is a reproduced baseline, not a verification of alpha.8 or later. An alpha.12 patch bundle was also recovered; its alternative upgrade patches require alpha.8, .9, .10 or .11 and do not apply directly to alpha.1. The later local checkout and full history were subsequently migrated as described below.

## Source recovery and engineering continuity

The original Git history was migrated intact to a private Primal Tree repository. The alpha.12 change includes 19 files, 1,249 inserted lines and 28 deleted lines, including autonomous research orchestration, simulated accounting and dashboard improvements. The migrated tree contains 23 test modules. A Windows/Linux offline verification workflow was added using pinned NumPy and Python 3.13; the first Windows/Linux run completed successfully on December 19, 2026. Subsequent CI is manual-only to conserve compute resources. No live execution or wagering is included in the workflow.

## Additional archive verification — December 20, 2026

A fresh isolated run of the original alpha.1 archive passed 146/146 unit tests with Python 3.13.5 and NumPy 2.3.5. This is not a rerun of the alpha.12 remote checkout; the latest migrated version retains its earlier cross-platform CI evidence.

## Next evidence

Preserve the existing successful cross-platform verification evidence and publish a reproducible synthetic-data or licensed-data benchmark. Use chronological splits, baseline comparisons, calibration and leakage checks. Research and simulated evaluation only.

[Portfolio](../README.md)
