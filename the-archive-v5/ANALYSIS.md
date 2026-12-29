# the-archive-v5 — Public Front-End Architectural Analysis

- **Source:** https://azends-demos.vercel.app/the-archive-v5/
- **Title:** The Archive | Curated Cars, Storage and Detailing in Cape Town
- **Captured:** 2026-12-29
- **Archive completeness:** 34 files saved (5.91 MB), 2 unavailable/skipped on origin.

## Architecture & Delivery Stack
- Single-file static HTML document with inline CSS (`<style>`) and inline vanilla JavaScript (`<script>`), plus locally mirrored media and self-hosted fonts.
- Structural elements: `1` form(s), `0` video element(s), `1` canvas element(s), `0` inline SVG(s).
- Runtime mechanics detected: `IntersectionObserver=True`, `requestAnimationFrame=True`, `scroll-hooks=True`, `prefers-reduced-motion=True`, `Three.js/WebGL=True`.
- Asset breakdown: `{".jpg": 19, ".woff2": 11, ".css": 1, ".html": 1, ".jpeg": 1, ".png": 1}`

## Design Tokens (`:root` / CSS Variables)
| Token | Value |
|---|---|
| `--paper` | `#f3f1ec` |
| `--card` | `#fbfaf7` |
| `--ink` | `#121212` |
| `--sub` | `#5d5a54` |
| `--line` | `rgba(18,18,18,.12)` |
| `--acc` | `#ff5b2e` |
| `--dark` | `#0b0b0b` |
| `--pad` | `clamp(20px,4.4vw,72px)` |
| `--ease` | `cubic-bezier(.16,1,.3,1)` |

## Typography & Motion
- **Font stacks:** `"Geist Mono",monospace`, `"Geist",system-ui,sans-serif`
- **CSS `@keyframes`:** `bar`

## Visible Section Hierarchy
- **H1:** Passion meets expertise.
- **H2 sections:**
  - Built by people who love cars.
  - The collection.
  - Name your number.
  - Everything, one address.
  - Somewhere safe to keep it.
  - A look around.
  - No pressure. No surprises.
  - Fair questions.
  - Come and see us.

## Largest Captured Assets
| Local Path | Content-Type | Size |
|---|---|---|
| `remote/thearchive.co.za/wp-content/uploads/2024/06/Archive-Simon-2023-6-scaled.jpg` | `image/jpeg` | 735.7 KB |
| `remote/thearchive.co.za/wp-content/uploads/2022/02/Bentley-Continental-GT-hero.jpg` | `image/jpeg` | 545.5 KB |
| `remote/thearchive.co.za/wp-content/uploads/2024/02/The-Archive-Hero-Slider-5-scaled.jpg` | `image/jpeg` | 513.0 KB |
| `remote/thearchive.co.za/wp-content/uploads/2023/03/The-Archive-Hero-Slider-1.jpg` | `image/jpeg` | 473.9 KB |
| `remote/thearchive.co.za/wp-content/uploads/2023/02/The-Archive-Hero-Slider-8.jpg` | `image/jpeg` | 356.8 KB |
| `remote/thearchive.co.za/wp-content/uploads/2024/02/The-Archive-Hero-Slider-1-scaled.jpg` | `image/jpeg` | 344.4 KB |
| `remote/thearchive.co.za/wp-content/uploads/2023/03/Detailing-2.jpg` | `image/jpeg` | 287.3 KB |
| `remote/thearchive.co.za/wp-content/uploads/2019/04/DSCF2491-e1554367735895.jpg` | `image/jpeg` | 281.1 KB |

## Origin Missing / Skipped Assets (Validated)
Every fetched resource was validated by HTTP status and `Content-Type` so soft-404 HTML pages were never saved as binary assets:
- `https://azends-demos.vercel.app/the-archive/img/-1024x683.jpg` — status `0` (`error:HTTP Error 404: Not Found`)
- `https://azends-demos.vercel.app/the-archive/img/4-1024x683.jpg` — status `0` (`error:HTTP Error 404: Not Found`)

## Run Offline
```bash
cd the-archive-v5
python3 -m http.server 8765 --bind 127.0.0.1
```
Then open `http://127.0.0.1:8765/`.
