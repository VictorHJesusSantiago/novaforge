# ADR 0003: Canvas2D before WebGL

- Status: Reconstructed from the current source and README

## Context

The engine needs a simple backend for early examples and a second backend that can demonstrate batched rendering without changing game systems.

## Decision

Keep a shared draw-list and renderer interface. Implement Canvas2D first as the straightforward baseline, then WebGL2 as a batching backend.

## Consequences

Examples can switch backends while keeping the scene and draw commands. Canvas2D remains intentionally simple; WebGL2 owns batching and GPU-specific resource management.
