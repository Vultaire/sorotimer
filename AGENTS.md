# AGENTS.md

Guidance for AI agents working in the **SoroTimer** repository.

## Project Overview

SoroTimer is a zero-build, static Progressive Web App (PWA) combining a countdown timer and stopwatch for soroban (abacus) and anzan practice. When the target time limit is reached, it plays a synthesized alert sound while continuing to count up.

- **License**: GPLv3 (`LICENSE.txt`)
- **Build / Dependencies**: None. Pure HTML, inline CSS, and vanilla JS. No package manager, bundler, linter, or test runner is configured.

## Repository Layout

- `index.html` — Entire application UI, styles, i18n dictionary, Web Audio synthesizer, state management, and service worker registration (~1,420 lines).
- `sw.js` — Service worker for offline caching (`CACHE_NAME` + `ASSETS` list).
- `manifest.json` / `manifest.ja.json` — PWA manifests for English and Japanese (`manifestLink` swaps dynamically based on language).
- `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` — App icons.
- `README.md` — Bilingual (Japanese / English) documentation.

## Architecture Notes (`index.html`)

- **Styling & Themes**: CSS variables in `:root` (light) and `[data-theme="dark"]` (dark). Theme changes also update `<meta name="theme-color">`.
- **Views & Modals**: Visibility is toggled with the `.hidden` class across `topBar`, `setupView`, `runningView`, `howToUseView`, `appFooter`, `installModal`, and `confirmDeleteModal`.
- **Persistence (`localStorage`)**:
  - `sorotimer_prefs`: `target`, `customMin`, `customSec`, `sound`, `volume`, `lang`, `theme`.
  - `sorotimer_history`: Array of completed session objects, capped at `MAX_SESSIONS = 50`.
- **Localization (`i18n`)**:
  - Supports three locales: `en`, `ja`, and `ja-kana` (Japanese for children—not merely no-kanji, but also using kid-friendly word choice and phrasing).
  - Strings are bound via `data-i18n` attributes and `applyTranslations()`. Keys starting with `instr` (plus `howToUseBody` and `footerCopyright`) are assigned with `innerHTML`; other `data-i18n` elements use `textContent`.
- **Audio**: Alerts (`tripleBeep`, `classic`, `softBell`, `twoToneDown`, `twoToneUp`, `woodblock`) are synthesized on the fly via the Web Audio API (`ensureAudioContext`, `playTone`, `playWoodblockTap`, `playAlertSound`). `AudioContext` is initialized/resumed on user interaction.
- **Timer Loop**: `startTraining()` records `startTime = Date.now()` and polls `updateDisplay()` every `100ms`. Crossing `getTargetMs()` sets `targetReached = true` and triggers `playAlertSound()` once without stopping the stopwatch.

## Key Conventions

1. **Bump the Service Worker cache version**: When modifying `index.html`, manifests, or icons, increment `CACHE_NAME` in `sw.js` (e.g., `sorotimer-v20` -> `sorotimer-v21`) so existing PWA installations update. If you add or remove static files, update `ASSETS` in `sw.js`.
2. **Keep paths relative**: The app must work both at a domain root and in a subdirectory (e.g. `/sorotimer/`). Use relative paths (`./`, `manifest.json`, etc.), never root-absolute `/...` paths.
3. **Keep all three locales in sync**: Any new or changed UI copy must be added to `en`, `ja`, and `ja-kana` in `i18n` (for `ja-kana`, use kid-friendly word choice and phrasing rather than merely stripping kanji from `ja`).
4. **Keep it dependency-free**: Avoid introducing build steps or external runtime dependencies unless explicitly requested.

## Local Verification

Serve the directory over HTTP (required for Service Worker and manifest testing):

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/` in a browser (and check DevTools Console / Application tab for JS errors or SW issues).

### Playwright UI Verification

When UI verification is requested, test against a local HTTP server using Playwright across **both Chromium and Firefox** on these target viewports:

- **Desktop (1080p landscape)**: `1920×1080` (`hasTouch: false`)
- **iPad 10th gen (portrait & landscape)**: `820×1180` and `1180×820` (`hasTouch: true`)
- **iPhone 14 (portrait & landscape)**: `390×844` and `844×390` (`hasTouch: true`)

Verify zero console/page errors, no unintended horizontal or vertical overflow (`scrollWidth <= innerWidth` and `scrollHeight <= innerHeight` where the view is meant to fit on screen), no overlapping UI elements, and expected desktop vs. touch interaction behavior.
