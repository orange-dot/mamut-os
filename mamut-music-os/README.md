# mamut-music-os

`mamut-music-os` is the new local product/spec repository inside the
`mamut-os` workspace.

The workspace direction is:

- `seL4` kernel
- `Microkit` system composition
- `LionsOS` as the operating-system base
- a new music-oriented system line built above that base

This repository starts docs-first on purpose.

It does not yet claim:

- service scaffolds
- build logic
- runtime code
- Linux-host runtime authority

The intended runtime posture is the opposite:

- Linux may be useful for tooling, editing, fixtures, and inspection
- `LionsOS` is the OS base
- trusted music-system runtime authority belongs in the `seL4` / `LionsOS`
  stack, not in a Linux host process

Current seed documents:

- [Platform Thesis](docs/THESIS.md)
- [Bootstrap Manifest](docs/BOOTSTRAP_MANIFEST.md)
- [Bootstrap Verification](docs/BOOTSTRAP_VERIFICATION.md)
