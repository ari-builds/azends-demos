# ecobuild-living — Public Front-End Architectural Analysis

- **Source:** https://azends-demos.vercel.app/ecobuild-living/
- **Title:** EcoBuild Living · Prefab eco-homes, built in 14 weeks
- **Captured:** 2026-12-29
- **Archive completeness:** 19 files saved (27.30 MB), 3 unavailable/skipped on origin.

## Architecture & Delivery Stack
- Single-file static HTML document with inline CSS (`<style>`) and inline vanilla JavaScript (`<script>`), plus locally mirrored media and self-hosted fonts.
- Structural elements: `4` form(s), `1` video element(s), `1` canvas element(s), `35` inline SVG(s).
- Runtime mechanics detected: `IntersectionObserver=True`, `requestAnimationFrame=True`, `scroll-hooks=True`, `prefers-reduced-motion=True`, `Three.js/WebGL=True`.
- Asset breakdown: `{".jpeg": 11, ".mp4": 2, ".woff2": 2, ".css": 1, ".html": 1, ".js": 1, ".png": 1}`

## Design Tokens (`:root` / CSS Variables)
| Token | Value |
|---|---|
| `--acc` | `#5A6E4D` |
| `--acc2` | `#B9CDA9` |
| `--stage` | `linear-gradient(180deg,#F1F4EB 0%,#DEE6D3 100%)` |
| `--chip` | `#fff` |
| `--chipc` | `#1C2218` |
| `--bg` | `#FBFAF6` |
| `--ink` | `#1C2218` |
| `--sage` | `#5A6E4D` |
| `--sage2` | `#7E9270` |
| `--soft` | `#ECF0E5` |
| `--mute` | `#767D6F` |
| `--grey` | `#ABAFA5` |
| `--line` | `#E6E6DE` |
| `--pad` | `clamp(20px,4.6vw,72px)` |
| `--ease` | `cubic-bezier(.2,.75,.1,1)` |

## Typography & Motion
- **Font stacks:** `'Figtree',system-ui,sans-serif`
- **CSS `@keyframes`:** `chipPop`, `csIn`, `xb`, `xc`, `xp`, `xz`

## Visible Section Hierarchy
- **H1:** Sustainable living.Tomorrow, today.
- **H2 sections:**
  - Design your home in 3D.Get a fixed quote back.
  - A home for everychapter of life.
  - Designed in 3D.Built exactly like it.
  - Faster to build.Cheaper to live in.
  - Not ready to design yet?Start with the numbers.
  - From first call to keysin 14 weeks. On average.
  - A home that stores carboninstead of costing it.
  - Families who moved infaster than they expected.
  - Homes at scale,for developers and partners.
  - An eco-home is easierto finance than you think.
  - Your eco-homestarts with one design.

## Largest Captured Assets
| Local Path | Content-Type | Size |
|---|---|---|
| `remote/videos.pexels.com/video-files/6008088/6008088-uhd_2732_1440_24fps.mp4` | `video/mp4` | 11128.9 KB |
| `remote/d8j0ntlcm91z4.cloudfront.net/user_3ENLM0AKeKmvf4tDqddMsnHGEvu/hf_20261219_212105_23c3d870-76ed-4f52-b6e1-8cd511223a36.e6f08d3c1245c5b59d5961fbf65c4520cf3310df6f5ddb7228244185e8e61c91.png` | `image/png` | 7961.0 KB |
| `remote/videos.pexels.com/video-files/6008088/6008088-hd_1366_720_24fps.mp4` | `video/mp4` | 2297.9 KB |
| `remote/images.pexels.com/photos/34053427/pexels-photo-34053427-a8ec82.jpeg` | `image/jpeg` | 1065.1 KB |
| `remote/images.pexels.com/photos/8112838/pexels-photo-8112838-a8ec82.jpeg` | `image/jpeg` | 822.8 KB |
| `remote/images.pexels.com/photos/8112303/pexels-photo-8112303-a8ec82.jpeg` | `image/jpeg` | 677.9 KB |
| `remote/cdn.jsdelivr.net/npm/three_0.160.0/build/three.module.min.js` | `application/javascript` | 655.0 KB |
| `remote/images.pexels.com/photos/8730072/pexels-photo-8730072-185e0d.jpeg` | `image/jpeg` | 454.8 KB |

## Origin Missing / Skipped Assets (Validated)
Every fetched resource was validated by HTTP status and `Content-Type` so soft-404 HTML pages were never saved as binary assets:
- `https://azends-demos.vercel.app/apple-touch-icon.png` — status `0` (`error:HTTP Error 404: Not Found`)
- `https://azends-demos.vercel.app/favicon.png` — status `0` (`error:HTTP Error 404: Not Found`)
- `https://azends-demos.vercel.app/icon.svg` — status `0` (`error:HTTP Error 404: Not Found`)

## Run Offline
```bash
cd ecobuild-living
python3 -m http.server 8765 --bind 127.0.0.1
```
Then open `http://127.0.0.1:8765/`.
