# ADR-0001: Technology Stack & Dependency Baseline for `some-bosta`

- **Status:** Proposed (Phase 0.5 `/dac:elicit` — awaiting final Gate `G-Elicit` sign-off)
- **Date:** 2026-12-27
- **Job Scope:** `backend-only`, `cybersecurity-blue-team`
- **Repository Boundary:** Standalone Rust crate (`some-of-cs/some-bosta`), Apache-2.0

## Decision

Adopt the `some-of-cs` Rust microkernel standard aligned with `some-paymob` (`v0.2.0`), `some-moyasar`, `some-stripe`, and `some-payment`:

- **Language & Toolchain:** Rust 2024 Edition, MSRV `1.85`, Cargo Resolver `"3"`, `#![forbid(unsafe_code)]`.
- **Core Runtime & Transport:** `reqwest = "0.12"` (ecosystem parity with `some-paymob` / `some-commerce`; `default-features = false`, `features = ["json"]`, pluggable `rustls-tls` default / `native-tls`), `tokio = "1.40"` (`sync`, `time`, `macros`, `rt`), `serde = "1.0"`, `serde_json = "1.0"`, `thiserror = "2.0"`, `url = "2.5"`, `base64 = "0.22"`, `tracing = "0.1"`.
- **Security & Secret Hygiene (`cybersecurity-blue-team`):**
  - `secrecy = "0.10"` (`0.10.3`) + `zeroize = "1.8"` (`derive`) for API keys and webhook secrets with `[REDACTED]` `Debug` output.
  - `hmac = "0.12"`, `sha2 = "0.10"` (pinned to `0.10` because `sha2 0.11.3` raised MSRV to `1.88.0`), and `subtle = "2.6"` for double-HMAC-SHA256 constant-time static webhook secret verification.
  - HTTPS-only transport enforcement in production/staging (`http://` permitted only behind `cfg(any(test, feature = "test-utils"))`).
- **Testing & Framework Parity (`examples/`):**
  - `wiremock = "0.6"` (optional `test-utils` feature + dev-dependency).
  - Full 4-framework reference server suite: `axum = "0.8"`, `actix-web = ">=4.18.2"` (patching `RUSTSEC-2026-0447` / `CVE-2026-128242` / `CVE-2026-134341` with `actix-http >=3.20.3`), `rocket = "0.5"` (`json`), and `tonic = "0.12"` + `prost = "0.13"`.

## Live-Verified Caveats

1. **`sha2` MSRV Constraint:** `sha2 0.11.3` (Nov 2026) requires Rust `1.88.0`. Keeping `sha2 = "0.10"` preserves MSRV `1.85` compatibility across `some-of-cs`.
2. **`actix-web` Security Floor:** `examples/actix_server.rs` must enforce `actix-web >= 4.18.2` (ideally `4.21+`) so compressed webhook payloads cannot trigger OOM DoS (`RUSTSEC-2026-0447`).
3. **`reqwest` 0.12 vs 0.13:** `reqwest 0.13.5` is the latest release on crates.io, while `some-paymob` pins `0.12`. Using `0.12` avoids duplicate HTTP/TLS stacks in `some-commerce` workspaces; upgrading to `0.13` can be coordinated ecosystem-wide.
