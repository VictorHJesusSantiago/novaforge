# Benchmarks

The browser benchmark compares Canvas2D and WebGL2 submission for sprite workloads. Results are a snapshot, not a promise for other devices.

## Captured run

Recorded on 2026-08-06 in HeadlessChrome 151, after 20 warm-up frames and across 120 measured frames. The runner is `benchmarks/run-browser.mjs`.

| Sprites | Canvas2D FPS | Canvas2D draw calls | WebGL2 FPS | WebGL2 draw calls | FPS ratio |
|---:|---:|---:|---:|---:|---:|
| 500 | 128.9 | 500 | 1081.1 | 8 | 8.39x |
| 2,000 | 74.6 | 2,000 | 651.1 | 8 | 8.72x |
| 8,000 | 33.9 | 8,000 | 164.1 | 8 | 4.84x |

The captured browser had no GPU acceleration. These figures illustrate batching behavior; they do not predict GPU throughput. Draw-call counts are the more portable comparison.

## Re-run

- `npm run bench` reports ECS and physics microbenchmarks.
- `npm run bench:browser` uses Playwright/Chromium and rewrites the ignored `benchmarks/browser-results.json` output.
