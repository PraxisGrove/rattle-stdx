# rattle-stdx

**The Extended Standard Library for the [Rattle](https://github.com/anthropics/rattle) Programming Language (`x86_64-linux`).**

`rattle-stdx` aggregates all **141** standalone [`PraxisGrove/rattle-*`](https://github.com/PraxisGrove) foundational libraries as Git submodules under [`crates/`](./crates) with a unified Bazel (`Bzlmod`, `9.3.1`) workspace.

## Quick Clone

```bash
git clone --recurse-submodules https://github.com/PraxisGrove/rattle-stdx.git
```

To pull the latest `main` across every submodule:

```bash
git submodule update --remote --merge
```

## Included Submodules (`crates/*` — 141 Packages)

| Layer | Submodule | Bazel Alias | Description |
|---|---|---|---|
| **I/O, Async, Sync & Consensus** | [`crates/rattle-io`](https://github.com/PraxisGrove/rattle-io) | `//:io` | Non-blocking Linux `epoll`, `RingBuf`, generational `Slab`, `TimerWheel`, clock, CSPRNG, RFC 1035 DNS |
| **I/O, Async, Sync & Consensus** | [`crates/rattle-async`](https://github.com/PraxisGrove/rattle-async) | `//:async` | Zero-`unsafe` `async/await` `Future` executor, `oneshot` channels, and `Sleep`/`Timeout` combinators |
| **I/O, Async, Sync & Consensus** | [`crates/rattle-sync`](https://github.com/PraxisGrove/rattle-sync) | `//:sync` | Lock-free atomic MPMC turnstile queue, CAS semaphore, cancellation token, seqlock cell, and circuit breaker |
| **I/O, Async, Sync & Consensus** | [`crates/rattle-cache`](https://github.com/PraxisGrove/rattle-cache) | `//:cache` | Zero-`unsafe` $O(1)$ arena `LruCache` (with per-entry TTL) and scan-resistant W-TinyLFU `TinyLfuCache` |
| **I/O, Async, Sync & Consensus** | [`crates/rattle-raft`](https://github.com/PraxisGrove/rattle-raft) | `//:raft` | Deterministic Sans-I/O Ongaro-Ousterhout Raft consensus state machine (election, replication, `InstallSnapshot`) |
| **I/O, Async, Sync & Consensus** | [`crates/rattle-crdt`](https://github.com/PraxisGrove/rattle-crdt) | `//:crdt` | Hybrid Logical Clocks (`HLC`), `VectorClock`, and convergent CRDTs (`GCounter`, `PNCounter`, `LWWMap`, `ORSet`) |
| **Math, Search, Sketch & IDs** | [`crates/rattle-bigint`](https://github.com/PraxisGrove/rattle-bigint) | `//:bigint` | Fixed `U256`/`U512` prime-field math and arbitrary-precision `BigUint` modular exponentiation |
| **Math, Search, Sketch & IDs** | [`crates/rattle-decimal`](https://github.com/PraxisGrove/rattle-decimal) | `//:decimal` | 128-bit exact base-10 financial `Decimal` with 6 explicit rounding modes |
| **Math, Search, Sketch & IDs** | [`crates/rattle-stats`](https://github.com/PraxisGrove/rattle-stats) | `//:stats` | Streaming quantiles (`TDigest`), Welford moments, EWMA, JS/KL/TV/Chi-Square divergences, and Wald `Sprt` |
| **Math, Search, Sketch & IDs** | [`crates/rattle-sketch`](https://github.com/PraxisGrove/rattle-sketch) | `//:sketch` | Probabilistic sketches: `HyperLogLog`, deletable `CuckooFilter`, `CountMinSketch`, and `SpaceSavingTopK` |
| **Math, Search, Sketch & IDs** | [`crates/rattle-roaring`](https://github.com/PraxisGrove/rattle-roaring) | `//:roaring` | Compressed hybrid Roaring 32-bit `RoaringBitmap` and 64-bit `RoaringTreemap` (`Array`/`Bitmap`/RLE `Runs`) |
| **Math, Search, Sketch & IDs** | [`crates/rattle-vector`](https://github.com/PraxisGrove/rattle-vector) | `//:vector` | Dense vector similarity, IEEE 754 `f16` & `SQ8` quantization, `HnswIndex` ANN search, and `SimHash`/`MinHash` |
| **Math, Search, Sketch & IDs** | [`crates/rattle-search`](https://github.com/PraxisGrove/rattle-search) | `//:search` | Positional inverted index, Okapi `BM25` ranking, exact phrase queries, and Damerau-Levenshtein fuzzy search |
| **Math, Search, Sketch & IDs** | [`crates/rattle-hash`](https://github.com/PraxisGrove/rattle-hash) | `//:hash` | SipHash-2-4/1-3, xxHash64 (`XXH64`), FNV-1a, Jump Consistent Hashing, `ConsistentHashRing`, and `BloomFilter` |
| **Math, Search, Sketch & IDs** | [`crates/rattle-uuid`](https://github.com/PraxisGrove/rattle-uuid) | `//:uuid` | RFC 9562 `UUIDv4`, `UUIDv5`, monotonic `UUIDv7`, Crockford Base32 `ULID`, and 64-bit `Snowflake` IDs |
| **Math, Search, Sketch & IDs** | [`crates/rattle-geo`](https://github.com/PraxisGrove/rattle-geo) | `//:geo` | WGS-84 `LatLon`, Base32 `Geohash` + 8-neighbor ring, Morton `QuadKey`, Haversine/Vincenty geodesics, and `GeoPolygon` |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-crypto`](https://github.com/PraxisGrove/rattle-crypto) | `//:crypto` | SHA-1/256/512, HMAC, PBKDF2, HKDF, X25519, Ed25519, ECDSA P-256, RSA-PSS, ChaCha20-Poly1305, AES-128-GCM |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-aes256`](https://github.com/PraxisGrove/rattle-aes256) | `//:aes256` | NIST FIPS 197 `AES-256` (encrypt/decrypt), `AES-256-CTR`, SP 800-38D `AES-256-GCM`, and RFC 3394 `AES-256-KW` |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-mlkem`](https://github.com/PraxisGrove/rattle-mlkem) | `//:mlkem` | NIST FIPS 203 Post-Quantum `ML-KEM-512/768/1024` and IETF Hybrid `X25519MLKEM768` key encapsulation |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-secp256k1`](https://github.com/PraxisGrove/rattle-secp256k1) | `//:secp256k1` | SEC 2 `secp256k1` curve, RFC 6979 low-S ECDSA, `ecrecover` + EIP-191/EIP-55 Ethereum addresses, and BIP-340 Schnorr |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-sha3`](https://github.com/PraxisGrove/rattle-sha3) | `//:sha3` | NIST FIPS 202 `SHA3-224/256/384/512`, `Keccak-256` (EIP-55), `SHAKE128/256`, and SP 800-185 `cSHAKE` & `KMAC` |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-blake3`](https://github.com/PraxisGrove/rattle-blake3) | `//:blake3` | Official BLAKE3 Merkle-tree hash, keyed MAC, `derive_key` KDF, arbitrary-length XOF, and RFC 7693 BLAKE2b |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-argon2`](https://github.com/PraxisGrove/rattle-argon2) | `//:argon2` | RFC 9106 Argon2 (`Argon2id`, `Argon2i`, `Argon2d` `v=19`) memory-hard password hashing and PHC string format |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-shamir`](https://github.com/PraxisGrove/rattle-shamir) | `//:shamir` | Shamir $(k, n)$ threshold secret sharing over $\text{GF}(2^8)$ with `SHA3-256` share armor and proactive refresh |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-merkle`](https://github.com/PraxisGrove/rattle-merkle) | `//:merkle` | RFC 6962 / RFC 9162 Audit Merkle Tree (inclusion & consistency proofs) and Merkle Sum Tree Proof-of-Reserves |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-x509`](https://github.com/PraxisGrove/rattle-x509) | `//:x509` | RFC 7468 PEM, ASN.1 DER codec, RFC 5958 PKCS#8 private key loader, and RFC 5280 X.509v3 CA chain verifier |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-tls`](https://github.com/PraxisGrove/rattle-tls) | `//:tls` | Sans-I/O RFC 8446 TLS 1.3 Client & Server (`Tls13Client`, `Tls13Server`) with `CertificateVerify` & `KeyUpdate` |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-auth`](https://github.com/PraxisGrove/rattle-auth) | `//:auth` | RFC 7519 JWT/JWS (`HS256`/`EdDSA`/`ES256`), RFC 6238 TOTP/HOTP, Base64URL/Base32, and GCRA rate limiting |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-jwk`](https://github.com/PraxisGrove/rattle-jwk) | `//:jwk` | RFC 7517 JWK/JWKS, RFC 7638 JWK Thumbprints, `kid`-routed JWT verification, and RFC 7516 JWE (`ECDH-ES`/`dir`) |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-cose`](https://github.com/PraxisGrove/rattle-cose) | `//:cose` | RFC 9052/9053 CBOR Object Signing and Encryption (`COSE_Sign1`/`Encrypt0`/`Mac0`/`Key`) and RFC 8392 `CWT` |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-paseto`](https://github.com/PraxisGrove/rattle-paseto) | `//:paseto` | PASETO v4 (`v4.local` XChaCha20+BLAKE2b & `v4.public` Ed25519) Platform-Agnostic Security Tokens & PASERK v4 |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-hpke`](https://github.com/PraxisGrove/rattle-hpke) | `//:hpke` | IETF RFC 9180 Hybrid Public Key Encryption (`DHKEM(X25519, HKDF-SHA256)`, `AES-128-GCM` & `ChaCha20Poly1305`) |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-totp`](https://github.com/PraxisGrove/rattle-totp) | `//:totp` | RFC 4226 HOTP, RFC 6238 TOTP (`SHA-1`/`SHA-256`/`SHA-512`), Base32, `otpauth://` URI, and anti-replay guard |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-oauth2`](https://github.com/PraxisGrove/rattle-oauth2) | `//:oauth2` | RFC 6749 OAuth 2.0, RFC 7636 PKCE (`S256`), OIDC Discovery & `id_token`, Introspection, and RFC 9449 `DPoP` |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-webauthn`](https://github.com/PraxisGrove/rattle-webauthn) | `//:webauthn` | W3C WebAuthn / FIDO2 CTAP2 `AuthenticatorData`, `clientDataJSON`, and COSE `EdDSA`/`ES256` passkey verifier |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-acme`](https://github.com/PraxisGrove/rattle-acme) | `//:acme` | IETF RFC 8555 ACME Flattened JWS protocol, RFC 2986 PKCS#10 SAN CSR, and `http-01`/`dns-01`/`tls-alpn-01` |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-ssh`](https://github.com/PraxisGrove/rattle-ssh) | `//:ssh` | RFC 4253/8731/8709 SSH-2 binary packet framer, `curve25519-sha256` KEX, `ssh-ed25519`, and OpenSSH `SSHSIG` v1 |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-noise`](https://github.com/PraxisGrove/rattle-noise) | `//:noise` | Sans-I/O Noise Protocol Framework Rev 34 (`Noise_NN`, `Noise_XX`, `Noise_IK` over `25519_ChaChaPoly_SHA256`) |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-compress`](https://github.com/PraxisGrove/rattle-compress) | `//:compress` | RFC 1951 DEFLATE (Stored/Fixed/Dynamic Huffman), RFC 1950 Zlib, RFC 1952 Gzip, and LZ4 Block compression |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-zstd`](https://github.com/PraxisGrove/rattle-zstd) | `//:zstd` | RFC 8878 Zstandard (`Zstd`) frame encoder/decoder, `RLE`/`Raw`/Literals blocks, skippable frames, and `XXH64` checksums |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-snappy`](https://github.com/PraxisGrove/rattle-snappy) | `//:snappy` | Google Snappy raw LZ77 block codec and Snappy Framing Format (`sNaPpY` stream + masked Castagnoli `CRC-32C`) |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-erasure`](https://github.com/PraxisGrove/rattle-erasure) | `//:erasure` | Systematic Cauchy Reed-Solomon $(k, m)$ erasure coding over $\text{GF}(2^8)$ with arbitrary $m$-shard loss recovery |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-tar`](https://github.com/PraxisGrove/rattle-tar) | `//:tar` | POSIX.1-1988 / UStar 512-byte `.tar` archive builder & reader with checksums and Zip-Slip path sanitization |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-zip`](https://github.com/PraxisGrove/rattle-zip) | `//:zip` | ISO/IEC 21320-1 / PKWARE `.zip` archive builder & reader (`Stored`/`DEFLATE`) with Zip-Slip & Zip-Bomb guards |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-ip`](https://github.com/PraxisGrove/rattle-ip) | `//:ip` | IPv4/IPv6 addresses, RFC 5952 formatting, CIDR `IpNet`, RFC 6890 SSRF classification, and LPM `IpTrie` |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-proxy`](https://github.com/PraxisGrove/rattle-proxy) | `//:proxy` | Sans-I/O HAProxy PROXY Protocol v1/v2 (ALPN/SNI TLVs), RFC 1928/1929 SOCKS5, and HTTP `CONNECT` tunnel codecs |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-ntp`](https://github.com/PraxisGrove/rattle-ntp) | `//:ntp` | IETF RFC 5905 NTPv4 48-byte wire codec, Era-1 2036 fixed-point timestamps, and Marzullo clock selection |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-stun`](https://github.com/PraxisGrove/rattle-stun) | `//:stun` | RFC 5389/8489 STUN and RFC 8656 TURN NAT traversal, `MESSAGE-INTEGRITY-SHA256`, `FINGERPRINT`, and `ChannelData` |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-dns`](https://github.com/PraxisGrove/rattle-dns) | `//:dns` | Sans-I/O RFC 1035 DNS wire codec, EDNS(0), RFC 8484 DoH, TCP framer, and SSRF-aware TTL/NXDOMAIN cache |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-quic`](https://github.com/PraxisGrove/rattle-quic) | `//:quic` | Sans-I/O RFC 9000 QUIC packet/frame codec, RFC 9001 QUIC-TLS Initial/1-RTT protection, and stream reassembly |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-http3`](https://github.com/PraxisGrove/rattle-http3) | `//:http3` | Sans-I/O RFC 9114 HTTP/3 framing, unidirectional control streams, settings validation, and RFC 9204 QPACK codec |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-grpc`](https://github.com/PraxisGrove/rattle-grpc) | `//:grpc` | Sans-I/O gRPC over HTTP/2 and gRPC-Web 5-byte framer, `gzip` compression, status/timeout codecs & router |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-openapi`](https://github.com/PraxisGrove/rattle-openapi) | `//:openapi` | OpenAPI v3.1.0 specification builder, structural linter, and JSON Schema 2020-12 runtime contract router |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-http`](https://github.com/PraxisGrove/rattle-http) | `//:http` | Sans-I/O RFC 9112 HTTP/1.1 client/server, `Transfer-Encoding: chunked`, and W3C SSE streaming |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-http2`](https://github.com/PraxisGrove/rattle-http2) | `//:http2` | Sans-I/O RFC 9113 HTTP/2 binary framing, stream/connection flow control, and RFC 7541 HPACK Huffman codec |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-multipart`](https://github.com/PraxisGrove/rattle-multipart) | `//:multipart` | Sans-I/O RFC 7578 `multipart/form-data` parser, injection-safe writer, and magic-byte MIME sniffer |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-websocket`](https://github.com/PraxisGrove/rattle-websocket) | `//:websocket` | Sans-I/O RFC 6455 WebSocket upgrade handshake, masked frame codec, and fragmentation reassembly |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-protobuf`](https://github.com/PraxisGrove/rattle-protobuf) | `//:protobuf` | Zero-panic Proto3 binary wire codec (LEB128 varint, ZigZag, packed fields) and 5-byte gRPC framer |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-mcp`](https://github.com/PraxisGrove/rattle-mcp) | `//:mcp` | Sans-I/O JSON-RPC 2.0 and Model Context Protocol (MCP) message codec, framer, and server router |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-graphql`](https://github.com/PraxisGrove/rattle-graphql) | `//:graphql` | Sans-I/O GraphQL lexer, recursive-descent AST parser, fragment/depth validator, and JSON execution engine |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-fix`](https://github.com/PraxisGrove/rattle-fix) | `//:fix` | Sans-I/O Financial Information eXchange (`FIX.4.2` / `FIX.4.4`) tag-value wire codec, framer, and session engine |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-sbe`](https://github.com/PraxisGrove/rattle-sbe) | `//:sbe` | FIX Simple Binary Encoding (`SBE` 1.0/2.0) & `SOFH` (`0xEB50`) zero-copy low-latency financial market-data codec |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-mqtt`](https://github.com/PraxisGrove/rattle-mqtt) | `//:mqtt` | Sans-I/O OASIS MQTT v3.1.1 & v5.0 binary packet codec, streaming framer, and `+`/`#` wildcard `TopicRouter` |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-nats`](https://github.com/PraxisGrove/rattle-nats) | `//:nats` | Sans-I/O CNCF NATS & JetStream wire protocol (`PUB`/`HPUB`/`MSG`/`HMSG`/`NATS/1.0` headers) & wildcard router |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-kafka`](https://github.com/PraxisGrove/rattle-kafka) | `//:kafka` | Sans-I/O Apache Kafka / Redpanda wire protocol (`ApiVersions`, `Metadata`, `Produce`, `Fetch`) and KIP-98 `RecordBatch v2` |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-amqp`](https://github.com/PraxisGrove/rattle-amqp) | `//:amqp` | Sans-I/O AMQP 0-9-1 (RabbitMQ) frame codec, recursive `FieldTable`, `BasicProperties`, and topic wildcard router |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-s3`](https://github.com/PraxisGrove/rattle-s3) | `//:s3` | AWS Signature Version 4 (`SigV4`) signer, presigned URLs, and Sans-I/O S3-compatible object storage client |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-smtp`](https://github.com/PraxisGrove/rattle-smtp) | `//:smtp` | Sans-I/O RFC 5321 SMTP client state machine, RFC 5322 MIME email builder, and RFC 8463 Ed25519 DKIM signer |
| **Database & Storage** | [`crates/rattle-postgres`](https://github.com/PraxisGrove/rattle-postgres) | `//:postgres` | Sans-I/O PostgreSQL v3 wire driver with `SCRAM-SHA-256` SASL and binary extended queries |
| **Database & Storage** | [`crates/rattle-mysql`](https://github.com/PraxisGrove/rattle-mysql) | `//:mysql` | Sans-I/O MySQL 8.0 / MariaDB wire codec, `caching_sha2_password` / `mysql_native_password`, and binary prepared statements |
| **Database & Storage** | [`crates/rattle-sqlite`](https://github.com/PraxisGrove/rattle-sqlite) | `//:sqlite` | Pure-Rattle SQLite 3 (`"SQLite format 3\0"`) multi-page Table B-Tree `.sqlite` database writer and reader |
| **Database & Storage** | [`crates/rattle-redis`](https://github.com/PraxisGrove/rattle-redis) | `//:redis` | Sans-I/O RESP2 and RESP3 streaming wire codec and command builder |
| **Database & Storage** | [`crates/rattle-sql`](https://github.com/PraxisGrove/rattle-sql) | `//:sql` | Injection-safe parameterized SQL builder (`Postgres` `$1` / `SQLite` `?1` / `MySQL` `?`) and migration planner |
| **Database & Storage** | [`crates/rattle-wal`](https://github.com/PraxisGrove/rattle-wal) | `//:wal` | Crash-safe Castagnoli `CRC32C` append-only Write-Ahead Log with torn-tail recovery |
| **Database & Storage** | [`crates/rattle-kv`](https://github.com/PraxisGrove/rattle-kv) | `//:kv` | Crash-safe embedded ordered key-value store backed by `rattle-wal` batches and atomic SSTable snapshots |
| **Database & Storage** | [`crates/rattle-tsdb`](https://github.com/PraxisGrove/rattle-tsdb) | `//:tsdb` | Columnar time-series engine with Gorilla delta-of-delta + XOR bit-stream compression and OHLC rollups |
| **Formats, Rules, Text & Time** | [`crates/rattle-json`](https://github.com/PraxisGrove/rattle-json) | `//:json` | Strict RFC 8259 JSON parser (64-bit integer preserving), escape-safe writer, and RFC 8785 Canonical JSON |
| **Formats, Rules, Text & Time** | [`crates/rattle-jsonschema`](https://github.com/PraxisGrove/rattle-jsonschema) | `//:jsonschema` | JSON Schema Draft 2020-12 compiler/validator, RFC 6902 JSON Patch, and RFC 7396 JSON Merge Patch |
| **Formats, Rules, Text & Time** | [`crates/rattle-jsonpath`](https://github.com/PraxisGrove/rattle-jsonpath) | `//:jsonpath` | IETF RFC 9535 JSONPath compiler, filter/slice/descendant evaluator, and §2.7 Normalized Path emitter |
| **Formats, Rules, Text & Time** | [`crates/rattle-expr`](https://github.com/PraxisGrove/rattle-expr) | `//:expr` | Sandboxed CEL-style policy, RBAC, and risk-rule expression compiler and step-budgeted evaluator |
| **Formats, Rules, Text & Time** | [`crates/rattle-wasm`](https://github.com/PraxisGrove/rattle-wasm) | `//:wasm` | W3C WebAssembly 1.0 (`\0asm\x01\0\0\0`) binary module parser/builder, validator, and fuel-metered stack VM |
| **Formats, Rules, Text & Time** | [`crates/rattle-bson`](https://github.com/PraxisGrove/rattle-bson) | `//:bson` | BSON v1.1 binary document encoder/decoder, 12-byte `ObjectId` codec, and Extended-JSON (`rattle-json`) bridge |
| **Formats, Rules, Text & Time** | [`crates/rattle-cbor`](https://github.com/PraxisGrove/rattle-cbor) | `//:cbor` | RFC 8949 CBOR binary decoder/encoder and §4.2 Core Deterministic Encoding (CDE) |
| **Formats, Rules, Text & Time** | [`crates/rattle-msgpack`](https://github.com/PraxisGrove/rattle-msgpack) | `//:msgpack` | MessagePack binary serialization codec, `ext -1` UTC nanosecond timestamps, and `rattle-json` bridge |
| **Formats, Rules, Text & Time** | [`crates/rattle-avro`](https://github.com/PraxisGrove/rattle-avro) | `//:avro` | Apache Avro 1.11 schema compiler, zero-tag ZigZag binary codec, and `Obj\x01` `.avro` container reader/writer |
| **Formats, Rules, Text & Time** | [`crates/rattle-parquet`](https://github.com/PraxisGrove/rattle-parquet) | `//:parquet` | Apache Parquet (`PAR1`) columnar writer/reader with Thrift Compact footer, dictionary encoding & row-group pruning |
| **Formats, Rules, Text & Time** | [`crates/rattle-arrow`](https://github.com/PraxisGrove/rattle-arrow) | `//:arrow` | Apache Arrow 64B-aligned columnar arrays, validity bitmaps, `RecordBatch`, `ARROW1` IPC file codec & compute kernels |
| **Formats, Rules, Text & Time** | [`crates/rattle-safetensors`](https://github.com/PraxisGrove/rattle-safetensors) | `//:safetensors` | HuggingFace `safetensors` zero-copy container writer & anti-polyglot validator plus `GGUF` v3 model inspector |
| **Formats, Rules, Text & Time** | [`crates/rattle-capnp`](https://github.com/PraxisGrove/rattle-capnp) | `//:capnp` | Cap'n Proto 64-bit zero-copy multi-segment framing, struct/list/far pointers, traversal guard & Packed stream |
| **Formats, Rules, Text & Time** | [`crates/rattle-xml`](https://github.com/PraxisGrove/rattle-xml) | `//:xml` | XXE-immune XML 1.0 parser, namespace-aware DOM helpers, and escape-safe XML writer |
| **Formats, Rules, Text & Time** | [`crates/rattle-toml`](https://github.com/PraxisGrove/rattle-toml) | `//:toml` | TOML v1.0 tables, arrays of tables, inline tables, and `.env` configuration parser |
| **Formats, Rules, Text & Time** | [`crates/rattle-yaml`](https://github.com/PraxisGrove/rattle-yaml) | `//:yaml` | YAML 1.2 Core Schema block/flow parser, literal/folded multiline scalars, and emitter |
| **Formats, Rules, Text & Time** | [`crates/rattle-ini`](https://github.com/PraxisGrove/rattle-ini) | `//:ini` | Section-order-preserving INI, `systemd` unit file, and `.gitconfig` parser and writer |
| **Formats, Rules, Text & Time** | [`crates/rattle-csv`](https://github.com/PraxisGrove/rattle-csv) | `//:csv` | RFC 4180 CSV/TSV parser, header-indexed `CsvTable`, and formula-safe `CsvWriter` |
| **Formats, Rules, Text & Time** | [`crates/rattle-cli`](https://github.com/PraxisGrove/rattle-cli) | `//:cli` | Declarative command-line flag, option, positional argument, subcommand, and `--help` generator |
| **Formats, Rules, Text & Time** | [`crates/rattle-regex`](https://github.com/PraxisGrove/rattle-regex) | `//:regex` | Linear-time $O(N \cdot M)$ Thompson NFA / PikeVM regular expression engine (ReDoS-immune) |
| **Formats, Rules, Text & Time** | [`crates/rattle-aho`](https://github.com/PraxisGrove/rattle-aho) | `//:aho` | Linear-time Aho-Corasick 256-way multi-pattern DFA, cross-chunk streaming cursor, and single-pass redactor |
| **Formats, Rules, Text & Time** | [`crates/rattle-markdown`](https://github.com/PraxisGrove/rattle-markdown) | `//:markdown` | CommonMark + GitHub Flavored Markdown (GFM) AST parser and XSS-safe HTML renderer |
| **Formats, Rules, Text & Time** | [`crates/rattle-unicode`](https://github.com/PraxisGrove/rattle-unicode) | `//:unicode` | East Asian display width, UAX #29 grapheme cluster segmenter, and Trojan-Source Bidi control scanner |
| **Formats, Rules, Text & Time** | [`crates/rattle-tokenizer`](https://github.com/PraxisGrove/rattle-tokenizer) | `//:tokenizer` | Byte-level BPE tokenizer, `.tiktoken` rank codec, `cl100k` Unicode pre-tokenizer, and BPE trainer |
| **Formats, Rules, Text & Time** | [`crates/rattle-diff`](https://github.com/PraxisGrove/rattle-diff) | `//:diff` | Myers $O(ND)$ shortest-edit-script diff, GNU Unified Diff formatter, and conflict-checking patch applier |
| **Formats, Rules, Text & Time** | [`crates/rattle-template`](https://github.com/PraxisGrove/rattle-template) | `//:template` | Mustache/Handlebars-style AST template compiler and HTML-escaped XSS-safe renderer |
| **Formats, Rules, Text & Time** | [`crates/rattle-semver`](https://github.com/PraxisGrove/rattle-semver) | `//:semver` | Semantic Versioning 2.0.0 parser, §11 precedence ordering, and Cargo-style `VersionReq` range matcher |
| **Formats, Rules, Text & Time** | [`crates/rattle-url`](https://github.com/PraxisGrove/rattle-url) | `//:url` | RFC 3986 URI/URL parser, percent-encoding, and query-string codec |
| **Formats, Rules, Text & Time** | [`crates/rattle-time`](https://github.com/PraxisGrove/rattle-time) | `//:time` | Proleptic Gregorian UTC calendar, RFC 3339 / ISO-8601, HTTP `IMF-fixdate`, and X.509 ASN.1 time |
| **Formats, Rules, Text & Time** | [`crates/rattle-cron`](https://github.com/PraxisGrove/rattle-cron) | `//:cron` | 5-field and 6-field Cron parser and leap-year-aware bitset UTC schedule calculator |
| **Observability** | [`crates/rattle-log`](https://github.com/PraxisGrove/rattle-log) | `//:log` | Structured single-line JSON logger and Prometheus 0.0.4 `/metrics` (`Counter`, `Gauge`, `Histogram`) |
| **Observability** | [`crates/rattle-trace`](https://github.com/PraxisGrove/rattle-trace) | `//:trace` | W3C Trace Context (`traceparent`/`tracestate`) propagation and OpenTelemetry OTLP/JSON span exporter |
| **Observability** | [`crates/rattle-otlp`](https://github.com/PraxisGrove/rattle-otlp) | `//:otlp` | CNCF OpenTelemetry Protocol (`OTLP/Protobuf` v1) binary wire encoder & decoder for `/v1/traces`, `/v1/metrics`, `/v1/logs` |
| **Observability** | [`crates/rattle-syslog`](https://github.com/PraxisGrove/rattle-syslog) | `//:syslog` | RFC 5424 & RFC 3164 Syslog, RFC 6587 TLS octet-counting stream framer, and SIEM `CEF:0` codec |
| **Observability** | [`crates/rattle-hdrhist`](https://github.com/PraxisGrove/rattle-hdrhist) | `//:hdrhist` | Gil Tene High Dynamic Range (`HDR`) $O(1)$ latency histogram with Coordinated-Omission correction & LEB128 snapshots |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-mldsa`](https://github.com/PraxisGrove/rattle-mldsa) | `//:mldsa` | NIST FIPS 204 Post-Quantum `ML-DSA-44/65/87` lattice digital signatures over `SHAKE128`/`SHAKE256` |
| **Formats, Rules, Text & Time** | [`crates/rattle-elf`](https://github.com/PraxisGrove/rattle-elf) | `//:elf` | Linux `x86_64` ELF64 binary parser, GNU Build-ID extractor, symbol/relocation inspector, and executable builder |
| **Formats, Rules, Text & Time** | [`crates/rattle-flatbuffers`](https://github.com/PraxisGrove/rattle-flatbuffers) | `//:flatbuffers` | Zero-copy FlatBuffers binary reader, bounds verifier, and bottom-up `FlatBufferBuilder` with vtable deduplication |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-wireguard`](https://github.com/PraxisGrove/rattle-wireguard) | `//:wireguard` | WireGuard `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s` handshake, TAI64N, RFC 6479 2048-bit anti-replay window & transport |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-ldap`](https://github.com/PraxisGrove/rattle-ldap) | `//:ldap` | RFC 4511 LDAPv3 ASN.1 BER wire codec and RFC 4515 Search Filter AST parser, formatter, and evaluator |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-bgp`](https://github.com/PraxisGrove/rattle-bgp) | `//:bgp` | RFC 4271 / RFC 6793 BGP-4 wire codec (`OPEN`/`UPDATE`/`NOTIFICATION`/`KEEPALIVE`), 4-octet ASN, and best-path selector |
| **Observability** | [`crates/rattle-snmp`](https://github.com/PraxisGrove/rattle-snmp) | `//:snmp` | RFC 1157 / 3416 / 7860 SNMPv1/v2c/v3 ASN.1 BER PDU codec, OID tree, and USM HMAC-SHA-256-192 authentication |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-imap`](https://github.com/PraxisGrove/rattle-imap) | `//:imap` | RFC 3501 / RFC 9051 IMAP4rev1/rev2 command builder, `{N}\r\n` literal-aware parser, and S-expression `FETCH` decoder |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-brotli`](https://github.com/PraxisGrove/rattle-brotli) | `//:brotli` | RFC 7932 Brotli LSB-first bitstream engine, canonical prefix-code decoder, LZ77 expander, and meta-block framing |
| **Formats, Rules, Text & Time** | [`crates/rattle-bencode`](https://github.com/PraxisGrove/rattle-bencode) | `//:bencode` | BEP 3 canonical Bencode strict parser/encoder, `.torrent` SHA-1/SHA-256 `info_hash`, and BEP 5 Kademlia XOR distance |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-slhdsa`](https://github.com/PraxisGrove/rattle-slhdsa) | `//:slhdsa` | NIST FIPS 205 Stateless Hash-Based Post-Quantum Digital Signatures (`SLH-DSA-SHAKE-128f` & `SLH-DSA-SHA2-128f`) |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-bls12381`](https://github.com/PraxisGrove/rattle-bls12381) | `//:bls12381` | BLS12-381 pairing-friendly curve (`Fp`/`Fp2`/`Fp6`/`Fp12`, `G1`/`G2`), Optimal Ate Pairing, RFC 9380 XMD & BLS aggregate signatures |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-ed448`](https://github.com/PraxisGrove/rattle-ed448) | `//:ed448` | RFC 7748 `X448` and RFC 8032 `Ed448` Goldilocks (`2^448 - 2^224 - 1`) Elliptic Curve Diffie-Hellman & signatures |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-sip`](https://github.com/PraxisGrove/rattle-sip) | `//:sip` | RFC 3261 SIP (Session Initiation Protocol) message codec & RFC 8866 SDP (Session Description Protocol) media/ICE parser |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-rtsp`](https://github.com/PraxisGrove/rattle-rtsp) | `//:rtsp` | RFC 2326 / 7826 RTSP control protocol, `$` interleaved TCP framing & RFC 3550 RTP/RTCP binary packet codec |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-dhcp`](https://github.com/PraxisGrove/rattle-dhcp) | `//:dhcp` | RFC 2131 / 2132 DHCPv4 & BOOTP wire codec, TLV options & deterministic lease pool allocator |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-radius`](https://github.com/PraxisGrove/rattle-radius) | `//:radius` | RFC 2865 / 2866 / 2869 RADIUS AAA wire codec, RFC 1321 MD5/HMAC-MD5 `Message-Authenticator` & PAP codec |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-ftp`](https://github.com/PraxisGrove/rattle-ftp) | `//:ftp` | RFC 959 / 2428 / 3659 FTP & FTPS multi-line reply parser, `PASV`/`EPSV` decoder & `MLSD` fact parser |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-icap`](https://github.com/PraxisGrove/rattle-icap) | `//:icap` | RFC 3507 ICAP `REQMOD`/`RESPMOD`/`OPTIONS` codec, `Encapsulated` byte offsets & `ieof` preview chunked framing |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-lzw`](https://github.com/PraxisGrove/rattle-lzw) | `//:lzw` | Variable-width 9..12-bit LZW (GIF LSB & TIFF/PDF MSB), Burrows-Wheeler Transform (`BWT`) & Move-To-Front (`MTF`) |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-pkcs12`](https://github.com/PraxisGrove/rattle-pkcs12) | `//:pkcs12` | RFC 7292 PKCS#12 (`.p12`/`.pfx`) keystore bundle codec, RFC 8018 PBES2 (`PBKDF2-HMAC-SHA256` + `AES-256-CBC`) & `HMAC-SHA256` MacData |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-ocsp`](https://github.com/PraxisGrove/rattle-ocsp) | `//:ocsp` | RFC 6960 OCSP (`CertId`, `OCSPRequest`, `BasicOCSPResponse`, nonce extension) & RFC 5280 X.509 CRL v2 revocation checker |
| **Crypto, PKI, Custody & Archives** | [`crates/rattle-kerberos`](https://github.com/PraxisGrove/rattle-kerberos) | `//:kerberos` | RFC 4120 Kerberos v5 ASN.1 DER `KrbTicket` codec & RFC 3961/3962 `nfold`, `DK`, `AES256-CTS-HMAC-SHA1-96` CS3 ciphertext stealing |
| **Observability** | [`crates/rattle-netflow`](https://github.com/PraxisGrove/rattle-netflow) | `//:netflow` | RFC 7011 IPFIX (NetFlow v10) Template/Data collector & exporter + sFlow v5 datagram header decoder |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-modbus`](https://github.com/PraxisGrove/rattle-modbus) | `//:modbus` | Modbus TCP (7-byte MBAP) & Modbus RTU (`CRC-16/MODBUS`) industrial telemetry & register PDU codec |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-coap`](https://github.com/PraxisGrove/rattle-coap) | `//:coap` | RFC 7252 / 7641 / 7959 CoAP binary framing, delta-encoded options, Observe & Block1/Block2 block-wise transfer |
| **Data, Storage & Protocols** | [`crates/rattle-cql`](https://github.com/PraxisGrove/rattle-cql) | `//:cql` | Apache Cassandra / ScyllaDB CQL Binary Native Protocol v4 (`STARTUP`, `QUERY`, `PREPARE`, `EXECUTE`, `RESULT Rows`) |
| **Network, Cloud, Financial & Messaging** | [`crates/rattle-thrift`](https://github.com/PraxisGrove/rattle-thrift) | `//:thrift` | Apache Thrift `TCompactProtocol` (ZigZag + field delta), `TBinaryProtocol`, 4-byte Framed Transport & `ThriftValue` DOM |
| **Data, Storage & Protocols** | [`crates/rattle-sstable`](https://github.com/PraxisGrove/rattle-sstable) | `//:sstable` | LevelDB/RocksDB-style `.sst` sorted string table with prefix-compressed Data Blocks, restart points, Bloom filter, Index Block & Castagnoli `CRC32C` |
| **Systems, Runtime & Verification** | [`crates/rattle-ebpf`](https://github.com/PraxisGrove/rattle-ebpf) | `//:ebpf` | RFC 9669 Linux eBPF 64-bit ISA assembler/disassembler, static DAG/bounds/init verifier & deterministic VM |

## License

Apache-2.0
