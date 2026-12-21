# rattle-stdx

**The Extended Standard Library for the [Rattle](https://github.com/anthropics/rattle) Programming Language (`x86_64-linux`).**

`rattle-stdx` aggregates all 14 standalone [`PraxisGrove/rattle-*`](https://github.com/PraxisGrove) foundational libraries as Git submodules under [`crates/`](./crates) with a unified Bazel (`Bzlmod`) workspace.

## Quick Clone

```bash
git clone --recurse-submodules https://github.com/PraxisGrove/rattle-stdx.git
```

To pull the latest `main` across every submodule:

```bash
git submodule update --remote --merge
```

## Included Submodules (`crates/*`)

| Layer | Submodule | Bazel Alias | Description |
|---|---|---|---|
| **I/O & Async** | [`crates/rattle-io`](https://github.com/PraxisGrove/rattle-io) | `//:io` | Non-blocking Linux `epoll`, `RingBuf`, generational `Slab`, `TimerWheel`, clock, CSPRNG, RFC 1035 DNS |
| **I/O & Async** | [`crates/rattle-async`](https://github.com/PraxisGrove/rattle-async) | `//:async` | Zero-`unsafe` `async/await` `Future` executor, `oneshot` channels, and `Sleep`/`Timeout` combinators |
| **Math & Precision** | [`crates/rattle-bigint`](https://github.com/PraxisGrove/rattle-bigint) | `//:bigint` | Fixed `U256`/`U512` prime-field math and arbitrary-precision `BigUint` modular exponentiation |
| **Math & Precision** | [`crates/rattle-decimal`](https://github.com/PraxisGrove/rattle-decimal) | `//:decimal` | 128-bit exact base-10 financial `Decimal` with 6 explicit rounding modes |
| **Crypto & Security** | [`crates/rattle-crypto`](https://github.com/PraxisGrove/rattle-crypto) | `//:crypto` | SHA-1/256/512, HMAC, PBKDF2, HKDF, X25519, Ed25519, ECDSA P-256, RSA-PSS, ChaCha20-Poly1305, AES-128-GCM |
| **Crypto & Security** | [`crates/rattle-tls`](https://github.com/PraxisGrove/rattle-tls) | `//:tls` | Sans-I/O RFC 8446 TLS 1.3 Client with cryptographic `CertificateVerify` & X.509 SPKI/validity checks |
| **Network Protocols** | [`crates/rattle-http`](https://github.com/PraxisGrove/rattle-http) | `//:http` | Sans-I/O RFC 9112 HTTP/1.1 client/server, `Transfer-Encoding: chunked`, and W3C SSE streaming |
| **Network Protocols** | [`crates/rattle-websocket`](https://github.com/PraxisGrove/rattle-websocket) | `//:websocket` | Sans-I/O RFC 6455 WebSocket upgrade handshake, masked frame codec, and fragmentation reassembly |
| **Database & Storage** | [`crates/rattle-postgres`](https://github.com/PraxisGrove/rattle-postgres) | `//:postgres` | Sans-I/O PostgreSQL v3 wire driver with `SCRAM-SHA-256` SASL and binary extended queries |
| **Database & Storage** | [`crates/rattle-wal`](https://github.com/PraxisGrove/rattle-wal) | `//:wal` | Crash-safe Castagnoli `CRC32C` append-only Write-Ahead Log with torn-tail recovery |
| **Formats & Core** | [`crates/rattle-json`](https://github.com/PraxisGrove/rattle-json) | `//:json` | Strict RFC 8259 JSON parser (64-bit integer preserving), escape-safe writer, and RFC 8785 Canonical JSON |
| **Formats & Core** | [`crates/rattle-url`](https://github.com/PraxisGrove/rattle-url) | `//:url` | RFC 3986 URI/URL parser, percent-encoding, and query-string codec |
| **Formats & Core** | [`crates/rattle-time`](https://github.com/PraxisGrove/rattle-time) | `//:time` | Proleptic Gregorian UTC calendar, RFC 3339 / ISO-8601, HTTP `IMF-fixdate`, and X.509 ASN.1 time |
| **Observability** | [`crates/rattle-log`](https://github.com/PraxisGrove/rattle-log) | `//:log` | Structured single-line JSON logger and Prometheus 0.0.4 `/metrics` (`Counter`, `Gauge`, `Histogram`) |

## License

Apache-2.0
