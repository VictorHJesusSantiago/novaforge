# Roadmap

This roadmap reflects the current source tree and the limitations documented in the root README. It is a maintenance guide rather than a release promise.

## Implemented

- Math primitives, ECS storage and staged scheduling.
- Canvas2D and WebGL2 renderers behind one draw-list interface.
- 2D collision detection/response, keyboard/mouse/gamepad input, audio and keyframe animation.
- Game composition, scenes, deterministic input replay and four runnable examples.
- Browser editor with scene tree, inspector, transform tools, undo/redo, JSON save/load, assets and timeline.
- Unit tests, strict JSDoc type checking, linting, package builds, docs-site packaging and dependency audit in CI.

## Candidate follow-up work

1. Restore and maintain the Markdown sources consumed by the docs site and keep the site build in CI.
2. Validate imported scene structure, impose entity/depth/size budgets and define a migration path for future scene versions.
3. Add frame, event and payload limits to replay parsing; the player currently validates the method allowlist.
4. Add integrity or same-origin policy for externally configured asset URLs.
5. Add a Content Security Policy and an accessibility/focus-management pass to example and editor pages.
6. Evaluate a uniform-grid broadphase and worker offloading against representative workloads before changing the engine's plain-ESM design.
