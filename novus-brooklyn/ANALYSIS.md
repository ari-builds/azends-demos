# novus-brooklyn — Public Front-End Architectural Analysis

- **Source:** https://azends-demos.vercel.app/novus-brooklyn/
- **Title:** Snow Removal Brooklyn NY | Commercial Snow & Ice Crews | Novus Maintenance
- **Captured:** 2026-12-29
- **Archive completeness:** 26 files saved (1.72 MB), 0 unavailable/skipped on origin.

## Architecture & Delivery Stack
- Single-file static HTML document with inline CSS (`<style>`) and inline vanilla JavaScript (`<script>`), plus locally mirrored media and self-hosted fonts.
- Structural elements: `0` form(s), `0` video element(s), `1` canvas element(s), `5` inline SVG(s).
- Runtime mechanics detected: `IntersectionObserver=True`, `requestAnimationFrame=True`, `scroll-hooks=True`, `prefers-reduced-motion=True`, `Three.js/WebGL=False`.
- Asset breakdown: `{".woff2": 11, ".png": 7, ".jpg": 6, ".css": 1, ".html": 1}`

## Design Tokens (`:root` / CSS Variables)
| Token | Value |
|---|---|
| `--ink` | `#0A0F1C` |
| `--ink2` | `#121A2B` |
| `--paper` | `#F5F7FA` |
| `--mute` | `#5E6878` |
| `--mute2` | `#8A93A3` |
| `--line` | `#E2E7EF` |
| `--ice` | `#1F5EFF` |
| `--ice2` | `#5B8CFF` |
| `--ice-soft` | `#EAF0FF` |
| `--mono` | `"Geist Mono",ui-monospace,Menlo,monospace` |

## Typography & Motion
- **Font stacks:** `Geist,system-ui,-apple-system,"Segoe UI",sans-serif`, `var(--mono)`
- **CSS `@keyframes`:** `fade`, `in`, `mq`, `up`, `zoom`

## Visible Section Hierarchy
- **H1:** Brooklyn, clearedbefore it opens.
- **H2 sections:**
  - Three kinds of site. One standard.
  - All of Brooklyn, from Crown Heights.
  - Before you ask.
  - Ready before it snows.

## Largest Captured Assets
| Local Path | Content-Type | Size |
|---|---|---|
| `assets/novus-brooklyn/img/novus-sidewalk-equipment.jpg` | `image/jpeg` | 270.1 KB |
| `assets/novus-brooklyn/img/novus-anti-icing.jpg` | `image/jpeg` | 249.7 KB |
| `assets/novus-brooklyn/img/novus-plowing.jpg` | `image/jpeg` | 249.0 KB |
| `assets/novus-brooklyn/img/novus-sidewalk-clearing.jpg` | `image/jpeg` | 226.5 KB |
| `assets/novus-brooklyn/img/novus-de-icing.jpg` | `image/jpeg` | 224.0 KB |
| `assets/novus-brooklyn/img/novus-hauling.jpg` | `image/jpeg` | 200.0 KB |
| `index.html` | `text/html` | 34.2 KB |
| `remote/fonts.gstatic.com/s/geist/v5/gyByhwUxId8gMEwcGFWNOITd.woff2` | `font/woff2` | 28.6 KB |

## Run Offline
```bash
cd novus-brooklyn
python3 -m http.server 8765 --bind 127.0.0.1
```
Then open `http://127.0.0.1:8765/`.
