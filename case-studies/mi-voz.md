# Mi Voz — Accessible bilingual communication

**Status:** v0.7-alpha private integration candidate, documented December 17, 2026. Not medically validated or production ready. The full original release archive has been recovered and migrated to a private canonical repository; physical device acceptance remains pending.

## Problem and implementation

An augmentative and alternative communication application designed to reduce interaction and reading requirements. The Spanish-first interface uses picture-based selections, large touch targets, reusable bilingual phrases, speech output, caregiver-managed customization and accessible settings.

```mermaid
flowchart TD
 A[Picture-first PWA] --> B[Bilingual phrase library]
 B --> C[Device speech or packaged audio]
 A --> D[Local preferences and caregiver content]
 A --> E[Optional private translation API]
 E --> F[Fixed reply library and explicit confirmation]
 E --> G[Server-side request quota]
 A --> H[Service worker and offline assets]
```

The alpha architecture uses browser-native HTML/CSS/JavaScript, a service worker, synthetic bilingual audio fallbacks, and an optional server-side translation adapter. AI suggestions are restricted to a fixed reply library and require deliberate confirmation; core communication boards remain available independently of the AI service.

## Documented verification

The December 17 release report records:
- 12 Node tests passed (9 mocked API/quota tests, 3 service-worker logic tests).
- Chromium DOM regression passed across four viewport sizes.
- 102 of 102 packaged audio clips decoded with FFmpeg.

These are reported release checks recovered from project documentation, not tests rerun for this portfolio. Actual served service-worker checks were blocked in the original test environment. Remote CI, live translation, physical mobile-device playback, offline installation, screen-reader and intended-user acceptance are not yet verified.

## Independent archive verification

On December 19, 2026, the original v0.5-alpha source archive was recovered. In an isolated environment using Node.js 22.16.0, `node verify.mjs` and `node --check api/conversation.mjs` both passed. These verify static assets and JavaScript syntax only, not runtime accessibility, physical-device behavior, live translation, or the newer v0.7-alpha. The older prototype is unsuitable for public API deployment without additional security controls.

## Recovered alpha.7 verification

On December 19, 2026, the complete original alpha.7 archive (127 files including 102 MP3 clips) was recovered from historical project files. Node.js 22.16.0 `npm test` passed 12/12 tests plus static and asset checks. The Chromium DOM/layout smoke suite passed across four viewports using mocked services. The served browser test was attempted but blocked by the environment at localhost navigation; actual service-worker activation and device acceptance remain unverified. No cloud compute, live API requests or deployment were used for these checks.

## Repository preservation

On December 19, 2026, the recovered v0.7-alpha snapshot was committed to a private Primal Tree repository (`0606232f`). The remote tree contains 128 files, including all 102 MP3 assets. This is a recovered release snapshot, not the original development commit history. The remote workflow is manual-only, with browser checks opt-in; no GitHub Actions runs have been consumed for this project.

## Additional offline verification — December 20, 2026

A fresh test run against the curated alpha.7 recovery archive using Node.js 22.16.0 passed all 12 Node tests and static checks. No model calls, installation or physical-device testing were performed.

## Next evidence

Test the target device, and publish a synthetic-data demonstration. Keep personal photos, backups, transcripts and credentials out of the public showcase. This application is not a substitute for emergency services or qualified medical interpretation.

[Portfolio](../README.md)
