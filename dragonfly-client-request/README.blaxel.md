# dragonfly-client-request (vendored)

Source: `dragonfly-client-request` 1.15.1 from crates.io, built from
[dragonflyoss/dragonfly-sdk](https://github.com/dragonflyoss/dragonfly-sdk)
`client-request/rust` at `11415b3e2fbb6cc92e45a88a28576f42717e1a82`.
`README.md` is copied unchanged. `Cargo.toml` takes reqwest,
reqwest-middleware, reqwest-tracing, oci-client and dragonfly-api from the
workspace. `src/` differs from the published crate in three test-only places:

- Two clippy fixes for Rust 1.95 (`std::slice::from_ref` in `selector.rs`, an
  array instead of `vec!` in `lib.rs`).
- `get_times_out_a_slow_reader_by_the_timeout_only` is `#[ignore]`d. reqwest
  0.13 keeps a body's read timeout running while the caller pauses between
  chunks; 0.12 restarted it on the next poll. A caller that holds a body
  longer than `read_timeout` between two reads now gets `RequestTimeout`.
  `dfctl` only sends preheat requests and never streams a body, so nothing in
  this repository reads a body that way.

## Why it is here

The published crate depends on reqwest 0.12 with `hickory-dns`, which locks
hickory-resolver and hickory-proto 0.25.2. Those versions have open advisories
with no 0.25 fix (GHSA-5j98-2g5x-46v6, GHSA-6f2x-v7q7-m7m5, GHSA-q2qq-hmj6-3wpp,
GHSA-3v94-mw7p-v465). The rest of the workspace already uses reqwest 0.13
(hickory 0.26.3). Only `dfctl` uses this crate, for preheat.

The TLS backend changes with the move. The published crate built reqwest with
rustls only. The workspace's reqwest keeps native-tls as its default backend,
so this crate's clients now use native-tls. They still accept any certificate
(`danger_accept_invalid_certs(true)`, as upstream does).

## When to drop it

When a dragonfly-client-request release moves to reqwest 0.13, delete this
directory, remove it from the workspace members, and set
`dragonfly-client-request = { version = "<that release>", features = ["preheat"] }`
in `dragonfly-client/Cargo.toml` again.
