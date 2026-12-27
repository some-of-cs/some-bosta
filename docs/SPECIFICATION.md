# `some-bosta` Technical Specification (`docs/SPECIFICATION.md`)

- **Repository:** `some-of-cs/some-bosta` (Standalone Rust Crate, Apache-2.0)
- **Edition / MSRV / Resolver:** Rust 2024 Edition, MSRV `1.85`, Cargo Resolver `"3"`, `#![forbid(unsafe_code)]`
- **Job Scope:** `backend-only`, `cybersecurity-blue-team`
- **Tech Stack Baseline:** [ADR-0001](tech/decisions/0001-tech-stack.md) (`reqwest 0.13.5`, `sha2 0.10`, `hmac 0.12`, `subtle 2.6`, `secrecy 0.10`, `zeroize 1.8`, `thiserror 2.0`, `wiremock 0.6`, `axum 0.8`, `actix-web >=4.18.2`, `rocket 0.5`, `tonic 0.12`)
- **Research & API Analysis Reference:** [docs/bosta-api-architecture.md](bosta-api-architecture.md)
- **System Diagrams:** [docs/tech/architecture-diagrams.md](tech/architecture-diagrams.md)

## 1. Crate Architecture & Feature Matrix

`some-bosta` is a lock-free, `Arc`-backed microkernel SDK (`BostaClient<S: Scope>`) exposing zero-clone `Copy` service handles (`client.deliveries()`, `client.pickups()`, `client.pickup_locations()`, `client.geo()`, `client.pricing()`, `client.analytics()`, `client.products()`, `client.onboarding()`).

| Feature Flag | Default | Dependencies | Exposed Surface |
| :--- | :---: | :--- | :--- |
| `core` | Yes | `reqwest`, `serde`, `serde_json`, `thiserror`, `secrecy`, `zeroize`, `url`, `tracing` | `BostaClient<S>`, `BostaConfig`, `BostaEnvironment`, `ApiKeyScope` typestates, `MoneyEgp` (piastres), `BostaError`, retry/backoff engine |
| `deliveries` | Yes | `core`, `base64` | Single/bulk create, get, track, search, count, update, terminate, bimodal `mass-awb` + optional 50-item auto-chunker |
| `pickups` | Yes | `core` | Pickups & pickup locations CRUD, default location, `available-dates`, `creationValidity`, recurring `repeatedData` |
| `geo` | Yes | `core` | Cities, zones, districts, `getAllDistricts`, `dropOffAvailability`/`pickupAvailability` checks, optional TTL cache |
| `pricing` | Yes | `core` | Live shipment fee calculator, insurance fee estimator, optional offline rate-card helper |
| `webhooks` | Yes | `core`, `hmac`, `sha2`, `subtle` | `BostaWebhookVerifier` (double-HMAC-SHA256 constant-time), `BostaIpAllowlist`, `BostaWebhookEvent`, 23-state & 24-NDR models, `InMemoryDeduplicator` |
| `fulfillment` | No | `core` | `BostaFulfillmentClient` (`https://api-fulfillment.bosta.co/api/v1`), inventory SKU sync, `smart` bulk orders with `uniqueOrderReference` idempotency |
| `analytics` | No | `core` | Dashboard counters, success rates, cash cycles, store product catalogue |
| `onboarding` | No | `core` | Admin registration, phone OTP verify/confirm, business creation, JWT login (`Bearer ` token isolated from shipping keys) |
| `async-stream` | No | `core`, `futures-core` | Async `Stream` auto-pagination over `POST /deliveries/search` and `GET /pickups` |
| `test-utils` | No | `core`, `webhooks`, `wiremock` | `BostaMockServer` + deterministic golden fixtures + canary redaction helpers |
| `some-delivery-adapter` | No | Optional future adapter boundary | Feature-gated integration point reserved for `some-of-cs/some-delivery` (`DeliveryProvider` + `BostaExt`) |
| `rustls-tls` / `native-tls` | `rustls-tls` | `reqwest/rustls` or `reqwest/native-tls` | Pure-Rust TLS default; optional native TLS |

## 2. Security & Blue-Team Invariants (`cybersecurity-blue-team`)

1. **Zero Unsafe Code:** `#![forbid(unsafe_code)]` at crate root and across all examples/tests.
2. **Compile-Time Scope Isolation (`ApiKeyScope`):**
   - `BostaClient<ReadOnly>`: `GET` and read-only operations only.
   - `BostaClient<ReadWrite>`: adds `POST` / `PUT` / `PATCH` (default scope).
   - `BostaClient<FullAccess>`: adds destructive `DELETE` operations (`terminate`, `delete_pickup`, `delete_pickup_location`).
3. **Raw `Authorization` Header (No `Bearer `):** Core API v2 business keys MUST be sent verbatim as `Authorization: <API_KEY>` (never prefixed with `Bearer `, which triggers HTTP `401` / `errorCode: 1028`). Admin JWT `Bearer ` auth is strictly isolated behind the opt-in `onboarding` feature.
4. **HTTPS-Only Production Transport:** `BostaEnvironment::Production` (`https://app.bosta.co/api/v2`) and `Staging` (`https://stg-app.bosta.co/api/v2`) reject non-HTTPS URLs. Plaintext `http://` base URLs are permitted solely under `cfg(any(test, feature = "test-utils"))` for local `wiremock` servers.
5. **Secret & PII Zeroization and Redaction:** API keys and webhook secrets are stored in `secrecy::SecretString` (`zeroize` on drop). Every `Debug` and `Display` implementation across clients, configs, requests, and errors MUST redact secrets and customer PII (`[REDACTED]`), verified by a Canary Secret Redaction test suite.
6. **Fail-Closed Double-HMAC Webhook Verification (`SEC-01`):**
   - Reject empty expected or provided secrets unconditionally.
   - Compute `HMAC-SHA256(domain_key, expected)` and `HMAC-SHA256(domain_key, provided)` and compare digests via `subtle::ConstantTimeEq` to prevent both timing side channels and secret-length leakage.
   - Support optional source-IP allowlisting against Bosta's published IPs (`34.89.199.241`, `35.246.223.19`).
7. **Framework Advisory Floor:** `examples/actix_server.rs` MUST enforce `actix-web >= 4.18.2` (`actix-http >= 3.20.3`) to mitigate `RUSTSEC-2026-0447` (`CVE-2026-128242`, `CVE-2026-134341`).

## 3. Functional Domain Specifications

### 3.1 Core Transport, Envelope Parsing & Retry Policy (`core`)
- Parse both HTTP status codes AND Bosta's JSON envelope (`{ "success": bool|"true", "message": String, "data": T, "errorCode": Option<u32>, "retryAfter": Option<u64> }`). Never rely solely on `error_for_status()`.
- Map Bosta error codes deterministically: `429` (`RateLimited { retry_after }` even when wrapped in HTTP `400`), `1028` (`Authentication`), `1061` (`BatchPartialValidation`), `1066` (`NotFound`), `1073` (`ConfigurationRequired`), `2150–2152` (`Validation`), `3001–3004`/`3009` (`InvalidAddress`), `3005–3008` (`Validation`).
- Retry policy: honor both HTTP `Retry-After` headers and JSON `retryAfter` fields with jittered exponential backoff on safe idempotent reads (`GET`, `/deliveries/search`, `/deliveries/count`); **never** auto-retry ambiguous network timeouts on non-idempotent `POST /deliveries` without explicit `businessReference` reconciliation.
- Monetary representation: `MoneyEgp` stored strictly as integer piastres (`u64` / `i64`; `102 EGP = 10_200` piastres), converted immediately at the serde boundary.

### 3.2 Deliveries & Bimodal AWB (`deliveries`)
- Typed `BostaOrderKind` enum encoding direction & COD invariants at compile time:
  - `Deliver` (`10` / `SEND`, `dropOffAddress`, COD `0..=30_000 EGP`)
  - `CashCollection` (`15` / `CASH_COLLECTION`, `pickupAddress`, COD `> 0` and `<= 30_000 EGP`, non-printable AWB)
  - `CustomerReturn` (`25` / `CUSTOMER_RETURN_PICKUP`, `pickupAddress`, refund COD only `<= 30_000 EGP`, non-printable AWB)
  - `Exchange` (`30` / `EXCHANGE`, `dropOffAddress`, COD `0..=30_000 EGP`)
- Pre-flight invariants: `firstLine.chars().count() > 5`, `cod <= 3_000_000` piastres, `escrow_prepaid <= cod`, `flex_ship => allow_to_open_package`, `allow_to_open_package => 1..=10` image URLs without mixing dashboard & external sources.
- Bimodal `mass-awb` (`POST /deliveries/mass-awb`, max 1,000 AWBs): typed as `enum AwbResult { Base64Pdf(String), DispatchedToEmail { message: String } }` (`<= 50` sync PDF, `51–1,000` email ZIP), plus `.decode_pdf_bytes()` and optional client-side 50-item chunker.
- Endpoints: create (`POST /deliveries?apiVersion=1`), bulk create (`POST /deliveries/bulk?apiVersion=1`), get (`GET /deliveries/business/{trackingNumber}`), tracking timeline (`GET /deliveries/{tracking}/tracking`), search (`POST /deliveries/search`), count (`POST /deliveries/count`), update (`PUT /deliveries/business/{trackingNumber}`), terminate (`DELETE /deliveries/business/{trackingNumber}/terminate` — verify exact path on Staging).

### 3.3 Geography & Directory Caching (`geo`)
- Default Egypt `countryId = "60e4482c7cb7d4bc4849c4d5"` with configurable country IDs for regional expansion.
- Endpoints: `GET /cities`, `GET /cities/{cityId}/zones`, `GET /cities/{cityId}/districts`, `GET /cities/getAllDistricts`.
- Optional in-memory `GeoDirectory` TTL cache (default 7 days) exposing bilingual lookup and pre-flight `dropOffAvailability` / `pickupAvailability` checks.

### 3.4 Webhooks, Polymorphic State Machine & NDR Codes (`webhooks`)
- Defensive serde: `trackingNumber` accepts JSON string or JSON integer (`StringOrInt`), `timeStamp` as Unix ms, `deliveryPromiseDate` as `DD-MM-YYYY`, `#[serde(default)]` without `deny_unknown_fields`.
- Full 23-state `BostaStateCode` enum with order-type-aware normalization disambiguating state `22` (`CRP` → `OutForPickup`, `EXCHANGE` → `OutForExchange`) and state `41` (`SEND`/`FXF_SEND` → `OutForDelivery`, `CRP`/`RTO`/`EXCHANGE` → `OutForReturn`), plus advisory `.is_likely_mutable()` and `.is_terminal()` helpers.
- `#[non_exhaustive]` `BostaExceptionCode` enum covering all 24 documented NDR codes (`1–8, 12–14, 20–30, 100–101`) plus `Unknown(u32)` and `.requires_merchant_action()` (`5, 13, 14, 22`).
- In-memory deduplicator keyed by `(tracking_number, state_code, time_stamp_ms)`.

### 3.5 Pickups, Pricing & Optional Wave-3 Modules (`pickups`, `pricing`, `fulfillment`, `analytics`, `onboarding`, `async-stream`)
- **Pickups:** `GET /pickups/creationValidity`, `GET /pickups/available-dates`, CRUD on `/pickups` and `/pickup-locations`, `PickupTimeSlot` enum (`Morning10To13`, `Afternoon13To16`, `Custom(String)`), recurring `repeatedData`.
- **Pricing:** `GET /pricing/shipment/calculator` (optional 12h TTL cache) + insurance fee estimator + optional offline rate-card helper (strictly integer piastres).
- **Fulfillment v1 (`fulfillment`):** Separate `BostaFulfillmentClient` targeting `https://api-fulfillment.bosta.co/api/v1` with separate API key, inventory SKU reads, and `POST /orders/bulk` supporting `uniqueOrderReference` idempotency and `smart: bool`.
- **Analytics & Onboarding:** Isolated behind opt-in feature flags; `async-stream` provides `Stream`-based auto-pagination.

### 3.6 Framework Reference Servers (`examples/`)
Full `some-of-cs` parity across four runnable servers gated behind `required-features = ["full"]`:
- `examples/axum_server.rs` (`axum 0.8`)
- `examples/actix_server.rs` (`actix-web >= 4.18.2`)
- `examples/rocket_server.rs` (`rocket 0.5`)
- `examples/tonic_grpc_server.rs` (`tonic 0.12` + `prost 0.13`)

## 4. Quality Gates & Verification Requirements

- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets --all-features -- -D warnings`
- `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps`
- Feature power-set builds: `--no-default-features`, `--features core`, default features, `--features fulfillment`, `--all-features`
- `BostaMockServer` offline golden-fixture suite (`StringOrInt` webhooks, 23 states, 24 NDR codes, bimodal AWB, HTTP `400` with `errorCode: 429` + `retryAfter`, HTTP `400` with `errorCode: 1066`)
- Canary secret-redaction audit asserting zero leaks of `api_key`, `webhook_secret`, `receiver.phone`, and `receiver.email` across all `Debug`/`Display` paths
- Live Staging verification checklist (`https://stg-app.bosta.co/api/v2`) prior to tagging `v0.1.0`
