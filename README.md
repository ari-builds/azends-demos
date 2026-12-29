# azends-demos

Offline-runnable archival clones of the 6 live public demos from `https://azends-demos.vercel.app/` (the remaining 138 historical routes from the reference index currently return HTTP 404 on Vercel).

Captured **2026-12-29** to the `igloo-inc-clone` / `oryzo-ai-clone` standard: every site includes rewritten local `index.html`, locally mirrored `assets/` and `remote/` media + fonts (validated by `Content-Type` to reject soft-404 HTML traps), `_manifest.json`, `_crawl-summary.txt`, and an architectural `ANALYSIS.md`.

## Cloned Sites

| Folder | Site Title | Source | Files | Size | Notes |
|---|---|---|---:|---:|---|
| [`ecobuild-living/`](./ecobuild-living/) | EcoBuild Living · Prefab eco-homes, built in 14 weeks | https://azends-demos.vercel.app/ecobuild-living/ | 19 | 27.30 MB | 3 origin 404/skipped |
| [`surrey-construction-live/`](./surrey-construction-live/) | Surrey Construction Ltd · Extensions, New Builds and Renovations in Surrey | https://azends-demos.vercel.app/surrey-construction-live/ | 13 | 2.17 MB | 3 origin 404/skipped |
| [`mcleods-hdekz4tsxt/`](./mcleods-hdekz4tsxt/) | Mcleod's Landscapes · Luxury Garden Design &amp; Build in Cheshire &amp; the Wirral | https://azends-demos.vercel.app/mcleods-hdekz4tsxt/ | 52 | 21.63 MB | Complete |
| [`the-archive-v5/`](./the-archive-v5/) | The Archive · Curated Cars, Storage and Detailing in Cape Town | https://azends-demos.vercel.app/the-archive-v5/ | 34 | 5.91 MB | 2 origin 404/skipped |
| [`novus-brooklyn/`](./novus-brooklyn/) | Snow Removal Brooklyn NY · Commercial Snow & Ice Crews · Novus Maintenance | https://azends-demos.vercel.app/novus-brooklyn/ | 26 | 1.72 MB | Complete |
| [`daniel-pack-007a5127/`](./daniel-pack-007a5127/) | Your video editing pack · Specialist Swimming | https://azends-demos.vercel.app/daniel-pack-007a5127/ | 4 | 0.05 MB | Complete |

## Run Any Demo Offline

```bash
cd ecobuild-living   # or any demo folder
python3 -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/` in your browser.

Captured for personal offline study and reference-architecture analysis. All original trademarks, copy, and third-party media belong to their respective owners.
