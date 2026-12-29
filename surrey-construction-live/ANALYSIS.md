# surrey-construction-live — Public Front-End Architectural Analysis

- **Source:** https://azends-demos.vercel.app/surrey-construction-live/
- **Title:** Surrey Construction Ltd | Extensions, New Builds and Renovations in Surrey
- **Captured:** 2026-12-29
- **Archive completeness:** 13 files saved (2.17 MB), 3 unavailable/skipped on origin.

## Architecture & Delivery Stack
- Single-file static HTML document with inline CSS (`<style>`) and inline vanilla JavaScript (`<script>`), plus locally mirrored media and self-hosted fonts.
- Structural elements: `1` form(s), `1` video element(s), `0` canvas element(s), `51` inline SVG(s).
- Runtime mechanics detected: `IntersectionObserver=True`, `requestAnimationFrame=True`, `scroll-hooks=True`, `prefers-reduced-motion=True`, `Three.js/WebGL=False`.
- Asset breakdown: `{".woff2": 7, ".webp": 2, ".css": 1, ".html": 1, ".jpg": 1, ".mp4": 1}`

## Design Tokens (`:root` / CSS Variables)
| Token | Value |
|---|---|
| `--ink` | `#0E0F11` |
| `--ink2` | `#17191C` |
| `--paper` | `#F5F3EE` |
| `--white` | `#FCFBF8` |
| `--stone` | `#E9E5DC` |
| `--gold` | `#B8955A` |
| `--gold-l` | `#E2C590` |
| `--gold-d` | `#8C6D3A` |
| `--mute` | `#6C6A65` |
| `--line` | `rgba(14,15,17,.1)` |
| `--pad` | `clamp(16px,4.5vw,64px)` |
| `--f` | `"Inter Tight",system-ui,-apple-system,"Segoe UI",sans-serif` |

## Typography & Motion
- **Font stacks:** `var(--f)`
- **CSS `@keyframes`:** `aur`, `draw`, `kb`, `lin`, `pulse`, `stepin`

## Visible Section Hierarchy
- **H1:** Built on trust.Backed by quality.
- **H2 sections:**
  - Tell us what you're building.
  - Four ways to get the home you want.
  - See the standard.
  - Real projects. Real clients.
  - Never wonder what's happening on site.
  - Simple from day one.
  - What clients say about Jake and the team.
  - Before you ask.
  - Ready to build the home you've pictured?

## Largest Captured Assets
| Local Path | Content-Type | Size |
|---|---|---|
| `assets/surrey-construction-live/img/hero.mp4` | `video/mp4` | 1577.9 KB |
| `assets/surrey-construction-live/img/hero.webp` | `image/webp` | 208.1 KB |
| `remote/fonts.gstatic.com/s/intertight/v9/NGSwv5HMAFg6IuGlBNMjxLsJ8ahuQ2e8Smg.woff2` | `font/woff2` | 87.7 KB |
| `index.html` | `text/html` | 70.5 KB |
| `remote/fonts.gstatic.com/s/intertight/v9/NGSwv5HMAFg6IuGlBNMjxLsH8ahuQ2e8.woff2` | `font/woff2` | 43.9 KB |
| `remote/fonts.gstatic.com/s/intertight/v9/NGSwv5HMAFg6IuGlBNMjxLsK8ahuQ2e8Smg.woff2` | `font/woff2` | 26.0 KB |
| `remote/fonts.gstatic.com/s/intertight/v9/NGSwv5HMAFg6IuGlBNMjxLsE8ahuQ2e8Smg.woff2` | `font/woff2` | 21.7 KB |
| `remote/fonts.gstatic.com/s/intertight/v9/NGSwv5HMAFg6IuGlBNMjxLsD8ahuQ2e8Smg.woff2` | `font/woff2` | 16.7 KB |

## Origin Missing / Skipped Assets (Validated)
Every fetched resource was validated by HTTP status and `Content-Type` so soft-404 HTML pages were never saved as binary assets:
- `https://azends-demos.vercel.app/img/hero.mp4` — status `0` (`error:HTTP Error 404: Not Found`)
- `https://azends-demos.vercel.app/img/hero.webp` — status `0` (`error:HTTP Error 404: Not Found`)
- `https://azends-demos.vercel.app/img/logo.webp` — status `0` (`error:HTTP Error 404: Not Found`)

## Run Offline
```bash
cd surrey-construction-live
python3 -m http.server 8765 --bind 127.0.0.1
```
Then open `http://127.0.0.1:8765/`.
