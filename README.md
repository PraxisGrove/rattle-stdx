# rattle-stdx

**The Extended Standard Library for the [Rattle](https://github.com/anthropics/rattle) Programming Language (`x86_64-linux`).**

`rattle-stdx` aggregates all **21** standalone [`PraxisGrove/rattle-*`](https://github.com/PraxisGrove) foundational libraries as Git submodules under [`crates/`](./crates) with a unified Bazel (`Bzlmod`, `9.3.1`) workspace.

## Quick Clone

```bash
git clone --recurse-submodules https://github.com/PraxisGrove/rattle-stdx.git
```

To pull the latest `main` across every submodule:

```bash
git submodule update --remote --merge
```

## Included Submodules (`crates/*` — 21 Packages)

| Layer | Submodule | Bazel Alias | Description |
|---|---|---|---|
| **I/O & Async** | [`crates/rattle-io`](https://github.com/PraxisGrove/rattle-io) | `//:io` | Non-blocking Linux `epoll`, `RingBuf`, generational `Slab`, `TimerWheel`, clock, CSPRNG, RFC 1035 DNS |
| **I/O & Async** | [`crates/rattle-async`](https://github.com/PraxisGrove/rattle-async) | `//:async` | Zero-`unsafe` `async/await` `Future` executor, `oneshot` channels, and `Sleep`/`Timeout` combinators |
| **Math & Precision** | [`crates/rattle-bigint`](https://github.com/PraxisGrove/rattle-bigint) | `//:bigint` | Fixed `U256`/`U512` prime-field math and arbitrary-precision `BigUint` modular exponentiation |
| **Math & Precision** | [`crates/rattle-decimal`](https://github.com/PraxisGrove/rattle-decimal) | `//:decimal` | 128-bit exact base-10 financial `Decimal` with 6 explicit rounding modes |
| **Crypto & Auth** | [`crates/rattle-crypto`](https://github.com/PraxisGrove/rattle-crypto) | `//:crypto` | SHA-1/256/512, HMAC, PBKDF2, HKDF, X25519, Ed25519, ECDSA P-256, RSA-PSS, ChaCha20-Poly1305, AES-128-GCM |
| **Crypto & Auth** | [`crates/rattle-tls`](https://github.com/PraxisGrove/rattle-tls) | `//:tls` | Sans-I/O RFC 8446 TLS 1.3 Client with cryptographic `CertificateVerify` & X.509 SPKI/validity checks |
| **Crypto & Auth** | [`crates/rattle-auth`](https://github.com/PraxisGrove/rattle-auth) | `//:auth` | RFC 7519 JWT/JWS (`HS256`/`EdDSA`/`ES256`), RFC 6238 TOTP/HOTP, Base64URL/Base32, and GCRA rate limiting |
| **Network & RPC** | [`crates/rattle-http`](https://github.com/PraxisGrove/rattle-http) | `//:http` | Sans-I/O RFC 9112 HTTP/1.1 client/server, `Transfer-Encoding: chunked`, and W3C SSE streaming |
| **Network & RPC** | [`crates/rattle-websocket`](https://github.com/PraxisGrove/rattle-websocket) | `//:websocket` | Sans-I/O RFC 6455 WebSocket upgrade handshake, masked frame codec, and fragmentation reassembly |
| **Network & RPC** | [`crates/rattle-protobuf`](https://github.com/PraxisGrove/rattle-protobuf) | `//:protobuf` | Zero-panic Proto3 binary wire codec (LEB128 varint, ZigZag, packed fields) and 5-byte gRPC framer |
| **Database & Storage** | [`crates/rattle-postgres`](https://github.com/PraxisGrove/rattle-postgres) | `//:postgres` | Sans-I/O PostgreSQL v3 wire driver with `SCRAM-SHA-256` SASL and binary extended queries |
| **Database & Storage** | [`crates/rattle-redis`](https://github.com/PraxisGrove/rattle-redis) | `//:redis` | Sans-I/O RESP2 and RESP3 streaming wire codec and command builder |
| **Database & Storage** | [`crates/rattle-wal`](https://github.com/PraxisGrove/rattle-wal) | `//:wal` | Crash-safe Castagnoli `CRC32C` append-only Write-Ahead Log with torn-tail recovery |
| **Database & Storage** | [`crates/rattle-kv`](https://github.com/PraxisGrove/rattle-kv) | `//:kv` | Crash-safe embedded ordered key-value store backed by `rattle-wal` batches and atomic SSTable snapshots |
| **Formats, CLI & Text** | [`crates/rattle-json`](https://github.com/PraxisGrove/rattle-json) | `//:json` | Strict RFC 8259 JSON parser (64-bit integer preserving), escape-safe writer, and RFC 8785 Canonical JSON |
| **Formats, CLI & Text** | [`crates/rattle-toml`](https://github.com/PraxisGrove/rattle-toml) | `//:toml` | TOML v1.0 tables, arrays of tables, inline tables, and `.env` configuration parser |
| **Formats, CLI & Text** | [`crates/rattle-cli`](https://github.com/PraxisGrove/rattle-cli) | `//:cli` | Declarative command-line flag, option, positional argument, subcommand, and `--help` generator |
| **Formats, CLI & Text** | [`crates/rattle-regex`](https://github.com/PraxisGrove/rattle-regex) | `//:regex` | Linear-time $O(N \cdot M)$ Thompson NFA / PikeVM regular expression engine (ReDoS-immune) |
| **Formats, CLI & Text** | [`crates/rattle-url`](https://github.com/PraxisGrove/rattle-url) | `//:url` | RFC 3986 URI/URL parser, percent-encoding, and query-string codec |
| **Formats, CLI & Text** | [`crates/rattle-time`](https://github.com/PraxisGrove/rattle-time) | `//:time` | Proleptic Gregorian UTC calendar, RFC 3339 / ISO-8601, HTTP `IMF-fixdate`, and X.509 ASN.1 time |
| **Observability** | [`crates/rattle-log`](https://github.com/PraxisGrove/rattle-log) | `//:log` | Structured single-line JSON logger and Prometheus 0.0.4 `/metrics` (`Counter`, `Gauge`, `Histogram`) |

## License

Apache-2.0
