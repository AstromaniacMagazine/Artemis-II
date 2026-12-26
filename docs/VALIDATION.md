# Validation record

Verified on 28 September 2026. Tested application commit: `f61f233`. Production release: `afdf5127a9067f9c`.

- [GitHub Actions run](https://github.com/AstromaniacMagazine/Artemis-II/actions/runs/36408517672): **successful checks and Pages deployment**.
- **7/7 content tests passed**, against both local-test and production builds.
- **33/33 browser tests passed** across desktop Chromium, phone Chromium and phone WebKit. The initial run caught invalid definition-list children; the markup was corrected before deployment. Automated WCAG scans pass; this is not a claim of a complete manual accessibility certification.
- **51/51 external links and media URLs passed** on 27 September; zero failures or unverified URLs. See `reports/links.json`.
- Live NASA liftoff audio and trailer playback were manually confirmed in the preview, with media ready and playback time advancing.
- Public release manifest, CSS, JavaScript and Squarespace installation file returned successfully after deployment. Manifest version matches the local production build.
- Desktop and iPhone screenshots are saved in `reports/desktop-opening.png` and `reports/phone-opening.png`.

- Static build: 14 sections; all initial HTML, anchors, image dimensions, responsive sources and metadata checked.
- Production gzip sizes: 12,793 bytes article HTML, 3,368 bytes CSS, 1,573 bytes JS. These exclude images, fonts and Squarespace platform resources. These are build sizes, not a Lighthouse score or real-user Core Web Vitals.
- Images: 31 distinct original image URLs processed into responsive WebP variants. Original downloads include files larger than 12 MB and 27 MB. No audio, video or YouTube iframe loads at initial render.
- External link report: `reports/links.json`; a nonzero `unverified` count is not a pass.
- Browser tests: CI covers desktop Chromium, phone Chromium, phone WebKit, 320 px, no JavaScript, keyboard operation, native disclosures, audio/video failure states, and successful/failed release updates. GitHub Actions retains traces and screenshots on failures.
- Live Squarespace: **not yet connected or verified**. The available browser session is at the Squarespace login screen. Its platform scripts, advertisements and global styles are outside the isolated build and may affect performance. Re-test on the actual magazine URL after installation.

No claim is made of guaranteed traffic growth, search ranking improvement, or measured live load-time reduction before the updated page is installed and measured.

## Link checker follow-up — 18 November 2026

The 16 November scheduled run passed 50 URLs, reported zero confirmed broken links and one unverified NASA SVS video. Node reproduced an incomplete certificate-chain error. Windows curl verified the same HTTPS video successfully without disabling certificate validation. The checker now uses this platform TLS fallback only for missing-issuer/intermediate-chain errors, preserves strict failures, and records underlying error codes. A fresh local strict run passed 51/51 links on 18 November. GitHub verification: https://github.com/AstromaniacMagazine/Artemis-II/actions/runs/44288920882 .
The GitHub verification also succeeded: 51 passed, zero failed, zero unverified.

## GitHub edition · 26 December 2026

[Run 52001467103](https://github.com/AstromaniacMagazine/Artemis-II/actions/runs/52001467103) passed 45 Playwright tests across desktop Chromium, phone Chromium and phone WebKit. Additional coverage includes all five outlined captions, mobile gallery navigation, the default Artemis III panel, a 320px opening without fonts or photographs and playback of a generated WAV fixture. Seven content checks passed. The strict external check passed 62/62 resources, including the on-demand films and audio. It checks HTTP responses and media types, not end-to-end playback of each remote file.

The production report contains 14,125 bytes of gzipped HTML, 4,034 bytes of gzipped CSS and 2,306 bytes of gzipped application JavaScript. Opening image candidates range from 10,458 to 32,120 bytes. These figures exclude Squarespace, media, fonts and the update loader. They do not establish live Core Web Vitals or search rankings. The public magazine URL still had the legacy opening during this check.
