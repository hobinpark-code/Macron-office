# Macron Office · 마카롱 비서실

A small, warm personal-assistant dashboard. One screen: live market prices, channels, automations, and today's weather — designed to be added to the home screen as a PWA.

## What's here

| File | Purpose |
| --- | --- |
| `index.html` | The whole dashboard (mobile-first, single file, no build step) |
| `data.json` | Dashboard data — this is the only file you normally edit |
| `manifest.json` | Web App Manifest for "Add to Home Screen" |
| `banner.png` | Hero banner |
| `icon-192.png`, `icon-512.png` | PWA icons (also `apple-touch-icon.png` for iOS) |

## Updating

Edit `data.json`, push, and the page picks it up on the next load (`index.html` fetches `./data.json` with a cache-busting query).

`index.html` also carries an embedded copy of the data as a fallback, so it renders when opened straight from disk. When you change `data.json`, update that `<script id="fallback-data">` block too if you care about offline/file:// use.

## Add to home screen

- **iPhone (Safari):** Share → 홈 화면에 추가
- **Android (Chrome):** Menu → 홈 화면에 추가

## Notes

- Public page — keep personal data out of `data.json`.
- No fonts, scripts, or trackers are required beyond an optional Google Fonts stylesheet; the layout falls back to system fonts.
