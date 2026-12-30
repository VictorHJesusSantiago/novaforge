# ADR 0007: Warm-started sequential impulses

- Status: Reconstructed from the current source and README

## Context

Rigid-body contacts need a practical iterative solver that behaves consistently for stacked and resting objects without introducing a large matrix solver.

## Decision

Resolve contacts with sequential impulses and reuse prior contact impulses as a warm start when contacts persist between steps.

## Consequences

Warm starting improves convergence for stable contacts at modest iteration counts. Contact-pair ordering and cache invalidation remain important for deterministic results.
