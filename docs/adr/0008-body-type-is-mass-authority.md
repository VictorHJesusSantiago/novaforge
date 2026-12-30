# ADR 0008: Body type is the mass authority

- Status: Reconstructed from the current source and README

## Context

Static, kinematic and dynamic bodies need distinct mass and inverse-mass behavior, and duplicated flags can describe contradictory states.

## Decision

Treat the rigid body's `type` as the authoritative source for mass behavior. Static and kinematic bodies have no dynamic inverse mass; dynamic bodies use their configured mass.

## Consequences

Solver behavior has one source of truth. Callers should change body type through the physics API so derived mass values remain consistent.
