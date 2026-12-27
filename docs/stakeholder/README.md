# Stakeholder Track: `some-bosta` Business Value, Open-Core Model & Executive Roadmap

## Problem & Value Proposition

Egyptian and MENA Rust e-commerce backends integrating with Bosta face three structural gaps:
1. **Stale Official SDKs:** Bosta's five official GitHub SDKs (`nodejs`, `php`, `python`, `java`, `ruby`) have had no updates since 2020–2021 and target legacy `/api/v1`; no official Rust SDK exists.
2. **High Operational Risk:** Bosta Core API v2 lacks native idempotency headers, lacks cryptographic webhook HMAC signatures, mixes JSON integer/string types for `trackingNumber`, and overloads state codes (`22`, `41`) depending on order type.
3. **Fragmented Multi-Carrier Future:** Merchants eventually expand beyond Bosta to Aramex, DHL Express, FedEx, or J&T Express.

`some-bosta` solves this by delivering an idiomatic, `#![forbid(unsafe_code)]`, security-hardened Rust SDK for Bosta Shipping API v2 (plus optional Fulfillment v1) that runs standalone with zero multi-carrier overhead while exposing a clean adapter boundary for the future `some-delivery` router.

## Ecosystem Alignment & Open-Core ROI

- **Some(CS) Open-Core Covenant:** Published under Apache-2.0 alongside `some-payment`, `some-stripe`, `some-moyasar`, and `some-paymob`.
- **Direct Synergy with `some-commerce`:** Completes the Egypt fulfillment leg alongside `some-paymob` (payments), enabling end-to-end Rust commerce deployments in MENA.
- **Enterprise Security Differentiation:** Compile-time API key scope isolation (`ReadOnly` / `ReadWrite` / `FullAccess`), double-HMAC-SHA256 constant-time static webhook verification, canary secret-redaction CI gates, and zero-unsafe guarantees reduce production breach and duplicate-shipment losses.

## Executive Wave Roadmap

| Wave | Target Release | Business Deliverables | Key Gate |
| :--- | :--- | :--- | :--- |
| **Wave 1** | `v0.1.0` | `core` transport + scope typestates, `geo` directory + cache, `deliveries` (CRUD, bulk, bimodal `mass-awb`), `test-utils` (`wiremock` + canary redaction) | Live Staging contract verification (`stg-app.bosta.co/api/v2`) + CI green |
| **Wave 2** | `v0.2.0` | `webhooks` (23 states, 24 NDR codes, constant-time secret + IP allowlist), `pickups` & `pickup-locations`, `pricing` calculator, full 4-framework reference servers (Axum, Actix-Web, Rocket, Tonic) | Security & advisory audit (`RUSTSEC` clean, zero canary leaks) |
| **Wave 3** | `v0.3.0` | Optional `fulfillment` v1 (`uniqueOrderReference` idempotency, `smart` bulk), `analytics`, `onboarding`, `async-stream` auto-pagination, `some-delivery-adapter` readiness boundary | Full Cargo feature power-set CI green |
