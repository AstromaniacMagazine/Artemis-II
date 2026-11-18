# Release status — 18 November 2026

The GitHub implementation is complete; the one-time Squarespace installation is NOT published. Do not rebuild from scratch.

- Source: `src/sections/` (14 independently editable sections).
- Production version: `959ce80e0cbb2e98`; editorial review date: 2 November 2026.
- Deployment and 33 browser tests passed on 2 November: https://github.com/AstromaniacMagazine/Artemis-II/actions/runs/41503224871
- Public magazine HTML checked 18 November: HTTP 200, legacy hero present, new `am-artemis` report absent.
- November 2 editor changes were not saved. The former in-app editor tab is no longer available on 18 November. Inspect the page afresh before modifying it.
- Recovery copy created earlier: Artemis II — Recovery 28 Sep 2026; disabled, Not Linked, slug `artemis-ii-mission-report-1`. Confirm it remains available before installation.

## Remaining website work

Follow `docs/DEPLOYMENT.md`: install the full production `dist/squarespace.html` into one block, remove the old blocks and their sections, verify automatic section height and mobile layout, update page SEO metadata, save, then verify the public URL and release version. Check current primary sources for changes since the editorial review. Keep the global footer intact.

Future browser-visible updates become automatic after this installation. The raw Squarespace HTML snapshot and social preview metadata still need a manual refresh after substantial editorial changes.

## November 16 link alert

The weekly check passed 50 URLs and could not verify one NASA SVS mission-map video; no HTTP broken links were reported. Reproduced Node `UNABLE_TO_VERIFY_LEAF_SIGNATURE` on November 18; Windows curl independently returned HTTP 200 and video/mp4 with TLS verification enabled. Commit `827378e` adds a platform-TLS fallback for intermediate-chain errors, retains strict failure reporting, adds network retry delays, and runs the weekly checker on Windows 2025. Verification run: https://github.com/AstromaniacMagazine/Artemis-II/actions/runs/44288920882 . Verified successful on 18 November: 51 passed, zero failed, zero unverified.

