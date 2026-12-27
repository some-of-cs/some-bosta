# Product Management Track: `some-bosta` Personas, User Journeys & Functional Scope

## Target Personas

1. **MENA Rust Backend Engineer:** Builds Axum, Actix-Web, Rocket, or Tonic commerce APIs; needs ergonomic, zero-clone SDK handles, compile-time guardrails against Bosta error codes (`3005–3008`, `2150–2152`, `1073`), and reliable webhook normalization.
2. **Security / Blue-Team Engineer:** Audits payment/logistics microservices; requires `#![forbid(unsafe_code)]`, `[REDACTED]` `Debug` formatting on all secrets/PII, constant-time webhook secret validation, HTTPS-only production transport, and patched framework dependencies.
3. **Platform / Multi-Carrier Architect:** Integrates `some-bosta` standalone today and plans to plug it into `some-delivery` later without rewriting business logic.

## Core User Journeys

1. **Checkout & Shipping Quote:** Fetch cached Egypt cities/zones/districts (`geo`), verify `dropOffAvailability`, and estimate EGP shipping/COD/insurance fees (`pricing`) in integer piastres.
2. **Order Creation & Label Printing:** Create typed shipments (`Deliver`, `CashCollection`, `CustomerReturn`, `Exchange`) with pre-flight validation (`firstLine > 5`, `cod <= 30_000 EGP`, `escrow <= cod`, `FlexShip => allowToOpenPackage` + `1..=10` images), then print AWBs via bimodal `mass-awb` (`<= 50` sync PDF bytes vs `51–1,000` async email ZIP, with optional auto-chunking).
3. **Pickup Scheduling:** Check `creationValidity` and `available-dates` (excluding Fridays/holidays), then book one-time or recurring pickups (max 1 per `businessLocationId` per day).
4. **Webhook Ingestion & State Normalization:** Verify static custom header secret in constant time (double-HMAC-SHA256) + optional Bosta source IP allowlist (`34.89.199.241`, `35.246.223.19`), deserialize string-or-int `trackingNumber` and `DD-MM-YYYY` dates, disambiguate polymorphic states `22` and `41` by order type, and route merchant-actionable NDR codes (`5`, `13`, `14`, `22`).
5. **Fulfillment & Back-Office (Wave 3):** Sync warehoused SKUs and submit `smart` idempotent bulk orders via Bosta Fulfillment API v1, query dashboard analytics/products, or automate merchant onboarding.

## Explicit Non-Goals (Out of Scope for `some-of-cs/some-bosta`)

- No GUI, web dashboard, or frontend assets (`has_gui: false`).
- No undocumented frontend-bundle ticket routes (`/tickets/business/elk`, `/tickets/create-for-multiple-deliveries`).
- No legacy `/api/v1` shipping client (Core Shipping API v2 only; Fulfillment API v1 is distinct and opt-in).
- No multi-carrier orchestration engine inside this repository (belongs in the separate `some-delivery` workspace; this repo exposes only the optional adapter boundary).
- No hardcoded mutable Egypt tariff constants as authoritative billing prices (live calculator is authoritative; offline rate card is strictly an optional helper).
