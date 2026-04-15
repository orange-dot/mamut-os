# Bootstrap Verification

This document records the first verified build path through the new
`mamut-os` workspace after bootstrap.

Verified on `2026-04-15`.

## Host Requirements Confirmed

- `rustc 1.94.0`
- `cargo 1.94.0`
- Rust target `x86_64-unknown-linux-musl`
- Rust target `aarch64-unknown-none`
- `sdfgen 0.28.1`

These were not speculative preferences. They were the concrete host
requirements needed to complete the first end-to-end build path with the
current upstream cut.

## Verified Build Path

The following path was built successfully:

1. Build `Microkit SDK` from the fresh upstream checkout in
   `/home/dev/sel4/mamut-os/microkit`
2. Use that SDK to build the LionsOS `posix_test` example in
   `/home/dev/sel4/mamut-os/lionsos/examples/posix_test`

Generated outputs:

- `microkit` SDK:
  `/home/dev/sel4/mamut-os/microkit/release/microkit-sdk-2.2.0-dev`
- LionsOS image:
  `/home/dev/sel4/mamut-os/lionsos/examples/posix_test/build/posix_test.img`
- LionsOS report:
  `/home/dev/sel4/mamut-os/lionsos/examples/posix_test/build/report.txt`

## Why This Matters

This confirms that the new workspace is not only cloned and detached
correctly, but also capable of producing:

- a local `Microkit` SDK from source
- a LionsOS example image using that SDK

That makes the workspace a valid base for the next `mamut-music-os`
system work.
