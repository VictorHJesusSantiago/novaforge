# ADR 0004: Fixed-timestep loop

- Status: Reconstructed from the current source and README

## Context

Variable frame durations make simulation and collision results depend on rendering speed and can produce large catch-up work after a pause.

## Decision

Accumulate elapsed time, clamp unusually large frame deltas, run zero or more fixed simulation steps, then run one variable-rate update and render with an interpolation alpha.

## Consequences

Simulation behavior is more reproducible across frame rates. Rendering may interpolate between fixed states, and the configured frame-time clamp intentionally discards excess elapsed time.
