# ADR 0006: Vertical-slice milestones

- Status: Reconstructed from the current source and README

## Context

Building isolated engine subsystems can leave their integration assumptions untested until late in the project.

## Decision

Deliver the engine in vertical slices that connect package behavior to a runnable example and its tests.

## Consequences

Each milestone exercises real package boundaries early. The examples are part of the architecture checks, while feature breadth remains constrained by the 2D scope.
