# psiphon-rust-core

Standalone Rust core for connecting to the official Psiphon network as a
reusable outbound transport (SDK-style), extracted from the singbox-rust
Psiphon outbound. One `Instance` = one server entry + one session; run many
instances concurrently to egress in different countries at the same time
(the official client connects to one country at a time).

License: GPL-3.0-or-later. Protocol constants and wire semantics are derived
from Psiphon Inc.'s `psiphon-tunnel-core` (GPL-3.0). This is an unofficial
reimplementation, not affiliated with Psiphon Inc.

## What works (verified live against the official network)

- Official server-list download + signature verification, region filtering
- Protocols: OSSH, TLS-OSSH, unfronted meek (HTTP), unfronted meek-HTTPS
- `Instance::connect_session` → SSH handshake → `open_direct_tcpip` streams
- Multi-instance concurrent egress (e.g. US + DE + JP + GB simultaneously)

## Present but not wired into `Instance` / not live-verified

`fronted_meek`, `inproxy`, `osl`, `tactics`, `udpgw`, `cdn_scanner` modules
compile and have unit tests, but are not connected to `Instance` and have not
been verified against the official network. UDP egress is not supported yet.

## Usage

```rust
use psiphon_rust::server_list::{download_default_server_list, filter_entries};
// 1. download + verify the official server list
// 2. filter_entries by egress region (e.g. "US") and protocol
// 3. Instance::new(config, entry, dialer) -> connect_session()
// 4. session.open_direct_tcpip("example.com", 443) -> AsyncStream
```

Keep the `Instance` alive for as long as you use its session: dropping the
`Instance` stops the session.

Runnable example (two regions concurrently, prints exit IP/country):

```sh
cargo run --example live_dual -- US DE
cargo run --example live_dual -- US DE --protocol TLS-OSSH
```

## Tests

```sh
cargo test
```
