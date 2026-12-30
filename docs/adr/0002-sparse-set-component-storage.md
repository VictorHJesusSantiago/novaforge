# ADR 0002: Sparse-set component storage

- Status: Reconstructed from the current source and README

## Context

Systems need to iterate entities that own selected component types without scanning unrelated entities or constructing archetype tables on every change.

## Decision

Store each component type in a sparse set keyed by entity index. Cache queries by component type and preserve a dense iteration list.

## Consequences

Common component queries stay direct and compact. Adding/removing components updates separate stores; archetype migration and automatic entity-reference remapping are not provided.
