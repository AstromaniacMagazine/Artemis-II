# Release status — 26 December 2026

The [GitHub edition](https://astromaniacmagazine.github.io/Artemis-II/) is deployed. The [magazine page](https://www.astromaniacmagazine.com/artemis-ii-mission-report) still serves the previous report. Publishing there requires a signed-in Squarespace editor.

- Application commit `8117c9c`, release `6f197d86059d07f8`. The deployed installation file matched the local production file byte for byte.
- [GitHub Actions verification](https://github.com/AstromaniacMagazine/Artemis-II/actions/runs/52001467103) passed 45 browser checks. All seven content checks passed. All 62 external URLs passed the strict check.
- The 14 sections are editable in `src/sections/`. Changes to main are checked and published to GitHub Pages automatically.
- The previous editor session expired. The recovery copy was created as Artemis II — Recovery 28 Sep 2026, disabled and Not Linked. Confirm its availability before replacing the report.

## Remaining work

Install the current production `dist/squarespace.html` in one code block following [the deployment guide](docs/DEPLOYMENT.md). Remove the superseded report sections and old navigation from the original page. Preserve the existing URL and site footer. Set the page description from `src/site.json`. Check the public page for one report, the correct version, mobile and desktop layout, navigation, gallery, audio, films and search metadata.

Once connected, future GitHub releases update the report in the browser. Substantial changes still need an occasional Squarespace snapshot and social metadata refresh.
