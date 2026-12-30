# NovaForge specification

This specification records the engine contracts that are exercised by the source and tests. The project README remains the detailed usage guide.

## Entity and component invariants

- An entity handle is a packed integer containing an index and generation; a stale handle must not identify a newly created entity.
- Destroying an already-dead entity is a no-op. Component storage is reclaimed when the world's deferred-destroy queue is flushed.
- Adding to a dead entity throws. Adding an existing component replaces its value.
- Component names are unique in the registry. Factories return fresh, plain-data instances.
- A component schema describes fields that the editor can inspect and reconstruct. Schema-free values are opaque JSON data.

## Simulation invariants

- Frame time is clamped to prevent a long pause from causing an unbounded catch-up loop.
- `fixedUpdate` runs zero or more times per frame; `update` runs once.
- Events are swapped before systems observe the frame. Systems in a stage execute in registration order when priorities tie.
- The draw list is rebuilt, culled, sorted, then submitted once per frame.

## Physics and editor invariants

- Collision filters are symmetric and contact pairs are ordered deterministically before resolution.
- Trigger enter/exit events represent overlap transitions, not every overlapping frame.
- Play mode runs the same `Game` instance; stopping restores the saved editor snapshot.
- Scene saves use versioned JSON. Entities receive fresh identities after load; identity remapping is not part of version 1.
- Replay records timestamps and the input manager's public raw-event methods. Only those methods are accepted by the replay player.

## Trust boundary

Scene files, replays and asset URLs may come from outside the process. Scene shape, resource budgets and asset integrity are not fully enforced yet; do not treat imported project data as safe until those limits are implemented.
