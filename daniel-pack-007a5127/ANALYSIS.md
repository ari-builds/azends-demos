# daniel-pack-007a5127 — Public Front-End Architectural Analysis

- **Source:** https://azends-demos.vercel.app/daniel-pack-007a5127/
- **Title:** Your video editing pack · Specialist Swimming
- **Captured:** 2026-12-29
- **Archive completeness:** 4 files saved (0.05 MB), 0 unavailable/skipped on origin.

## Architecture & Delivery Stack
- Single-file static HTML document with inline CSS (`<style>`) and inline vanilla JavaScript (`<script>`), plus locally mirrored media and self-hosted fonts.
- Structural elements: `0` form(s), `0` video element(s), `0` canvas element(s), `0` inline SVG(s).
- Runtime mechanics detected: `IntersectionObserver=False`, `requestAnimationFrame=False`, `scroll-hooks=False`, `prefers-reduced-motion=False`, `Three.js/WebGL=False`.
- Asset breakdown: `{".woff2": 2, ".css": 1, ".html": 1}`

## Design Tokens (`:root` / CSS Variables)
No CSS custom properties declared in `:root`.

## Typography & Motion
- **Font stacks:** `Sora,system-ui,sans-serif`, `inherit`
- **CSS `@keyframes`:** None

## Visible Section Hierarchy
- **H1:** Your video editing pack
- **H2 sections:**
  - Set it up, about 5 minutes
  - Then send it a video

## Largest Captured Assets
| Local Path | Content-Type | Size |
|---|---|---|
| `remote/fonts.gstatic.com/s/sora/v17/xMQbuFFYT72XzQUpDqW1KX4.woff2` | `font/woff2` | 32.9 KB |
| `remote/fonts.gstatic.com/s/sora/v17/xMQbuFFYT72XzQspDqW1KX7wmA.woff2` | `font/woff2` | 15.2 KB |
| `index.html` | `text/html` | 3.2 KB |
| `remote/fonts.googleapis.com/fonts-2293a72965.css` | `text/css` | 2.4 KB |

## Run Offline
```bash
cd daniel-pack-007a5127
python3 -m http.server 8765 --bind 127.0.0.1
```
Then open `http://127.0.0.1:8765/`.
