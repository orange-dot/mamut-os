# Platform Thesis

`mamut-music-os` exists as the product/system line inside the new
`mamut-os` workspace.

The workspace posture is:

- fresh upstream ecosystem sources
- local-only git after bootstrap
- `LionsOS` as the operating-system base
- full local source for the dependency graph that `LionsOS` expects

The system posture is:

- not Linux-runtime-first
- not a host DAW shell with stronger branding
- not a repackaged userspace audio stack

It is instead:

- a new music-oriented OS line on top of `seL4`, `Microkit`, and `LionsOS`
- a place to define protected services, runtime authority, cadence ownership,
  and evidence surfaces for musical systems
- a docs-first line before new implementation scaffolding begins

Linux is intentionally out of scope as runtime authority for this line.

Linux may still matter later for:

- authoring tools
- adapters
- inspection
- development fixtures

But it is not the canonical runtime owner.
