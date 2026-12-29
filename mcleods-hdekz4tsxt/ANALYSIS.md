# mcleods-hdekz4tsxt — Public Front-End Architectural Analysis

- **Source:** https://azends-demos.vercel.app/mcleods-hdekz4tsxt/
- **Title:** Mcleod's Landscapes | Luxury Garden Design &amp; Build in Cheshire &amp; the Wirral
- **Captured:** 2026-12-29
- **Archive completeness:** 52 files saved (21.63 MB), 0 unavailable/skipped on origin.

## Architecture & Delivery Stack
- Single-file static HTML document with inline CSS (`<style>`) and inline vanilla JavaScript (`<script>`), plus locally mirrored media and self-hosted fonts.
- Structural elements: `1` form(s), `0` video element(s), `0` canvas element(s), `57` inline SVG(s).
- Runtime mechanics detected: `IntersectionObserver=True`, `requestAnimationFrame=True`, `scroll-hooks=True`, `prefers-reduced-motion=True`, `Three.js/WebGL=False`.
- Asset breakdown: `{".jpg": 51, ".html": 1}`

## Design Tokens (`:root` / CSS Variables)
| Token | Value |
|---|---|
| `--bone` | `#f4f2ec` |
| `--paper` | `#fbfaf7` |
| `--ink` | `#1b1e1a` |
| `--ink-2` | `#4a4f47` |
| `--mute` | `#7d8279` |
| `--moss` | `#3e4a35` |
| `--sage` | `#a9b39a` |
| `--stone` | `#d8d1c3` |
| `--line` | `rgba(27,30,26,.13)` |
| `--glow` | `#e9c98a` |
| `--pad` | `clamp(20px,4.4vw,72px)` |
| `--ease` | `cubic-bezier(.22,.8,.2,1)` |
| `--l` | `120" d="M60 86V52M60 64 46 50M60 58l14-12M60 72l-12-6"/>
          <ellipse class="leaf" style="animation-delay:.2s" cx="44" cy="46" rx="7" ry="4.5" transform="rotate(-30 44 46)"/>
          <ellipse class="leaf" style="animation-delay:.35s" cx="76" cy="42" rx="7" ry="4.5" transform="rotate(30 76 42)"/>
          <ellipse class="leaf" style="animation-delay:.5s" cx="46" cy="64" rx="6" ry="4" transform="rotate(-20 46 64)"/>
          <ellipse class="leaf" style="animation-delay:.6s" cx="60" cy="44" rx="6" ry="9"/>
          <path class="ln-draw" style="--l:80` |

## Typography & Motion
- **Font stacks:** `'General Sans',system-ui,-apple-system,Segoe UI,sans-serif`
- **CSS `@keyframes`:** `bulb`, `draw`, `fade`, `flame`, `grow`, `leaf`, `loopdraw`, `pencil`, `prog`, `slab`, `spin`, `up`, `vzl`

## Visible Section Hierarchy
- **H1:** Luxury gardens,designed andbuilt by us.
- **H2 sections:**
  - Tell us about your garden.
  - From first sketch to finished garden.
  - Try the materials on your garden.
  - See your garden before it's built.
  - Everything outside, under one roof.
  - Gardens we've built.
  - What our clients say.
  - Gardens across Cheshire &amp; the Wirral.
  - Your garden, finally finished.

## Largest Captured Assets
| Local Path | Content-Type | Size |
|---|---|---|
| `assets/mcleods-hdekz4tsxt/img/viz-day.jpg` | `image/jpeg` | 2820.8 KB |
| `assets/mcleods-hdekz4tsxt/img/viz-eve.jpg` | `image/jpeg` | 1971.2 KB |
| `assets/mcleods-hdekz4tsxt/img/l-dw4.jpg` | `image/jpeg` | 538.5 KB |
| `assets/mcleods-hdekz4tsxt/img/l-dw5.jpg` | `image/jpeg` | 519.9 KB |
| `assets/mcleods-hdekz4tsxt/img/c-design.jpg` | `image/jpeg` | 505.0 KB |
| `assets/mcleods-hdekz4tsxt/img/c-d3.jpg` | `image/jpeg` | 501.1 KB |
| `assets/mcleods-hdekz4tsxt/img/c-d4.jpg` | `image/jpeg` | 492.8 KB |
| `assets/mcleods-hdekz4tsxt/img/w-design.jpg` | `image/jpeg` | 478.4 KB |

## Run Offline
```bash
cd mcleods-hdekz4tsxt
python3 -m http.server 8765 --bind 127.0.0.1
```
Then open `http://127.0.0.1:8765/`.
