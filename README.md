# some-bosta

An idiomatic, `#![forbid(unsafe_code)]`, microkernel-architected Rust SDK (Rust 2024 Edition, MSRV 1.85) for the **Bosta Shipping API (v2)**, designed to run standalone or plug into the unified **`some-delivery`** multi-carrier router behind an optional adapter feature flag.

Part of the **Some(CS)** open-core Rust commerce ecosystem alongside `some-payment`, `some-stripe`, `some-moyasar`, and `some-paymob`.

## Architecture & Research Documentation

- [Bosta API Deep Analysis & `some-delivery` Multi-Carrier Architecture](docs/bosta-api-architecture.md)

## Planned Crate Capabilities

- **Compile-Time API Key Scope Isolation:** `BostaClient<ReadOnly>`, `BostaClient<ReadWrite>`, and `BostaClient<FullAccess>` typestates.
- **Core Shipping API v2:** Deliveries (`Deliver`, `CashCollection`, `CustomerReturn`, `Exchange`), bulk creation, tracking, bimodal Air Waybills (`<= 50` Base64 PDF / `51-1,000` async email ZIP), pickups, pickup locations, Egypt city/zone/district directory, and live fee calculators.
- **Fail-Closed Webhook Verification:** Double-HMAC-SHA256 constant-time static secret validation (`subtle::ConstantTimeEq`), optional Bosta source-IP allowlisting (`34.89.199.241`, `35.246.223.19`), and order-type-aware state normalization across all 23 state codes and 24 NDR exception codes.
- **Optional Modules:** Bosta Fulfillment API v1 (`fulfillment`), analytics and products (`analytics`), onboarding (`onboarding`), async pagination (`async-stream`), offline `wiremock` test harness (`test-utils`), and unified multi-carrier integration (`some-delivery-adapter`).

## License

Licensed under Apache License, Version 2.0 (with dual MIT / Apache-2.0 compatibility per the Some(CS) Open-Core Covenant).