# Architecture

NovaForge is a browser-first 2D engine made of plain ECMAScript modules. Its nine packages separate math, entity/component storage, rendering, physics, input, audio, animation, runtime composition and the visual editor. Four example games exercise the public package APIs.

## Dependency direction

`math` is independent. `core` depends on `math`; higher-level packages compose the core abstractions rather than having the core import browser-facing features. Packages are exposed through `src/index.js` barrels. The root workspace aliases package names to source so examples can hot-reload without building the engine first.

## Frame pipeline

1. `Game.frame(now)` advances the fixed-timestep clock and swaps queued events.
2. The scheduler runs `preUpdate`, zero or more `fixedUpdate` steps, and one `update` stage.
3. Physics updates contacts and emits transition events during the simulation stages.
4. Rendering clears and rebuilds the draw list, culls against the camera, sorts commands, then submits through the selected Canvas2D or WebGL2 backend.
5. Deferred entity destruction is flushed after the frame's systems finish.

## Editor

The editor wraps a live `Game` and its `World`. Its scene tree, schema-driven inspector, transform gizmos, command stack, asset panel and timeline operate on that world. Save/load uses the versioned serializer in `packages/editor/src/serializer.js`.

## Runtime boundaries

The simulation packages can run without a DOM. Browser APIs are used at the edges for rendering, audio, input and asset loading. Replay is deterministic only when the same input events and frame timestamps are supplied to the same engine behavior.
