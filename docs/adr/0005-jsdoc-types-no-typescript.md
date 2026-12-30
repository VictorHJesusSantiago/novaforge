# ADR 0005: JSDoc types, no TypeScript source

- Status: Reconstructed from the current source and README

## Context

The engine aims to expose plain ESM source directly to browsers and Node without requiring consumers to run a TypeScript compilation step.

## Decision

Write JavaScript modules with JSDoc annotations and check them with strict `tsc --noEmit` settings. Keep engine package source free of a TypeScript build requirement.

## Consequences

The repository keeps a direct-source development loop and catches many contract errors statically. Types rely on JSDoc quality and are not a runtime validator for external JSON.
