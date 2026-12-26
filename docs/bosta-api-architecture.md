# Architecting `some-bosta` and the `some-delivery` Rust Ecosystem: Deep Bosta API Analysis and Multi-Carrier Adapter Design

Building a production-grade Rust SDK for Bosta (`some-bosta`) alongside a unified multi-carrier crate (`some-delivery`) requires bridging two very different design worlds. Bosta's Core API v2 is an Egypt-centric, cash-on-delivery (COD) last-mile logistics API with undocumented JSON quirks, order-type-dependent state codes, and static-secret webhooks without HMAC signatures, whereas a unified multi-carrier router inspired by the `some-of-cs` payment ecosystem (`some-payment`, `some-stripe`, `some-moyasar`, and `some-paymob`) relies on HTTP-free domain primitives, compile-time safety invariants, constant-time security verification, and fail-closed capability discovery. The cleanest way to resolve that tension without building a leaky lowest-common-denominator abstraction is to mirror `some-payment`'s microkernel pattern: ship `some-bosta` as an independent, zero-clone, feature-gated Rust SDK with full Bosta fidelity, and wire it into a three-crate `some-delivery` workspace (`some-delivery-core`, `some-delivery`, and `some-delivery-testing`) behind an optional `some-delivery-adapter` feature flag and a `BostaExt` escape-hatch trait.

Before reserving crate names on crates.io, note one practical naming detail: standard English spelling (`some-delivery`) matches the rest of the `some-of-cs` ecosystem (`some-payment`, `some-commerce`, `some-validation`) and avoids permanent spelling friction in downstream `Cargo.toml` manifests and Rust `use` paths (though every architectural detail applies identically under `some-delivary`).

Three upstream realities should shape the implementation plan from the start. First, Bosta's five official GitHub SDKs (`bosta-nodejs`, `bosta-php`, `bosta-python`, `bosta-java`, and `bosta-ruby`) have seen no updates since late 2020 through April 2021 and reflect legacy `/api/v1` conventions, so live schema verification against Bosta's Staging Swagger (`https://stg-app.bosta.co/docs`) is essential before locking `v0.1.0` response structs. Second, Bosta operates two distinct REST platforms -- Core Shipping API v2 (`https://app.bosta.co/api/v2`) and Bosta Fulfillment API v1 (`https://api-fulfillment.bosta.co/api/v1`) -- with separate API keys, separate idempotency semantics, and incompatible webhook payloads. Third, Bosta's public documentation omits formal response schemas for several endpoints, numeric Core v2 rate-limit thresholds, and non-Egypt `countryId` identifiers (such as Saudi Arabia), meaning the SDK must combine defensive `serde` deserialization with dynamic `Retry-After` handling and configurable regional IDs rather than hardcoded assumptions.

## Ecosystem Architecture: Translating the `some-payment` Pattern to `some-delivery`

Across `some-payment`, `some-stripe`, `some-moyasar`, and `some-paymob`, the `some-of-cs` ecosystem enforces a cohesive systems-engineering standard: Rust 2024 Edition, MSRV 1.85, Cargo Resolver `"3"`, `#![forbid(unsafe_code)]`, open-core MIT/Apache-2.0 (or Apache-2.0) licensing, integer minor-unit monetary representations (`Money` / `MinorUnitAmount`), `secrecy::SecretString` paired with `zeroize::ZeroizeOnDrop`, `[REDACTED]` `Debug` formatting for secrets and PII, pure-Rust `rustls` TLS defaults, and offline `wiremock` conformance suites. Translating this architecture to logistics cleanly separates carrier-specific microkernels from the multi-carrier orchestration layer.

### Microkernel Crate Topology Bridging `some-bosta` Into the `some-delivery` Router

```mermaid
flowchart TB
    APP["Application Layer<br/>(Axum / Actix-Web / Rocket / Tonic / Serverless)"]

    subgraph WS["some-delivery Workspace"]
        DELIVERY["some-delivery<br/>DeliveryOrchestrator · CarrierRegistry · CountryRoutingPolicy<br/>ZoneCoverageFilter · RateShoppingPolicy · CarrierCooldown<br/>IdempotencyBoundary · WebhookDispatcher · HookChain"]
        CORE["some-delivery-core (HTTP-Free)<br/>Money (piastres) · NormalizedAddress · UnifiedTrackingStatus<br/>LabelOutput · DeliveryCapabilities · DeliveryProvider SPI<br/>Pickup/Rating/Geo/Webhook Capability Traits · BostaExt"]
        TEST["some-delivery-testing<br/>CarrierConformanceSuite · Canary Secret Redaction Audit<br/>Adversarial Webhook & Idempotency Fixtures"]
    end

    subgraph BOSTA_REPO["Standalone Repository: some-of-cs/some-bosta"]
        BOSTA["some-bosta (Microkernel SDK)<br/>BostaClient&lt;ReadOnly | ReadWrite | FullAccess&gt;<br/>deliveries · pickups · geo · pricing · webhooks<br/>Optional: fulfillment · analytics · onboarding · test-utils"]
        ADAPTER["BostaAdapter + impl BostaExt<br/>(feature = 'some-delivery-adapter')"]
        BOSTA --> ADAPTER
    end

    OTHER["Future Carriers & Plugins<br/>(some-dhl · some-aramex · some-jt · Custom Providers)"]

    APP -->|"Multi-carrier routing"| DELIVERY
    APP -.->|"Standalone direct usage"| BOSTA
    DELIVERY --> CORE
    DELIVERY -->|"feature = 'bosta'"| ADAPTER
    DELIVERY -.->|"feature = 'dhl' / custom"| OTHER
    ADAPTER --> CORE
    OTHER --> CORE
    TEST --> CORE
    TEST -.->|"Conformance checks"| ADAPTER
```

*Layered crate topology mirroring `some-payment`: application code targets `some-delivery` and HTTP-free traits in `some-delivery-core`, while `some-bosta` operates either standalone or behind the optional `some-delivery-adapter` feature gate.*

Adopting `some-payment`'s three-crate workspace structure -- `some-payment-core`, `some-payment`, and `some-payment-testing` -- delivers immediate dependency hygiene for `some-delivery`. Keeping `some-delivery-core` strictly HTTP-free (zero `reqwest`, `tokio::net`, or TLS dependencies) allows third-party developers to implement `DeliveryProvider` for regional couriers such as Mylerz, ShipBlu, or custom fleets without pulling in conflicting HTTP or TLS versions. Meanwhile, keeping `some-bosta` in its own repository and crate mirrors `some-stripe`, `some-moyasar`, and `some-paymob`: teams shipping exclusively with Bosta pay zero compilation overhead for multi-carrier routing, while `some-delivery` includes `some-bosta` behind `features = ["bosta"]`.

### Structural Mapping From Payment Primitives to Delivery Primitives

| `some-of-cs` Payment Pattern | Proven Source Crate | Direct `some-delivery` / `some-bosta` Equivalent | Architectural Rationale |
| :--- | :--- | :--- | :--- |
| HTTP-free core primitives (`Money`, `CurrencyCode`, `ProviderId`) | `some-payment-core` | `Money` (minor units), `CarrierId`, `ShipmentRef`, `UnifiedTrackingStatus` | Eliminates floating-point drift on COD and shipping fees; keeps core traits decoupled from `reqwest`. |
| `PaymentCapabilities` bitmask + fail-closed checks | `some-payment-core` | `DeliveryCapabilities` bitmask (`COD`, `EXCHANGE`, `CRP`, `WEBHOOK_HMAC`, `SYNC_LABEL`) | Prevents routing an Exchange or Cash Collection shipment to a carrier that lacks support. |
| `SecretKey` vs `PublishableKey` compile-time isolation | `some-moyasar` | `ApiKeyScope` typestate (`ReadOnly`, `ReadWrite`, `FullAccess`) | Prevents `ReadOnly` or `ReadWrite` keys from invoking destructive `DELETE` terminate/cancel routes at compile time. |
| `ConstantTimeSecretVerifier` (double-HMAC-SHA256) | `some-moyasar` | `BostaWebhookVerifier` (double-HMAC-SHA256 on static header/query secret) | Bosta sends no HMAC signature; double-HMAC mitigates both timing side channels and secret-length leakage. |
| `PaymobExt` escape-hatch trait | `some-paymob` | `BostaExt` escape-hatch trait | Exposes FlexShip, `escrowInfo` prepaid splitting, `allowToOpenPackage` images, and Bosta Fulfillment without bloating core traits. |
| `CountryRoutingPolicy` + `FallbackChain` | `some-payment` | `CountryRoutingPolicy` + `ZoneCoverageFilter` + `RateShoppingPolicy` + `CarrierCooldown` | Logistics routing requires district coverage checks (`dropOffAvailability`) and rate comparison beyond country codes. |
| `IdempotencyBoundary` + `IdempotencyStore` | `some-payment` | `IdempotencyBoundary` + `businessReference` reconciliation | Bosta Core API v2 lacks native idempotency headers; client-side leasing + `businessReference` lookup prevents duplicate bookings. |
| Lock-free `Arc<Core>` + `Copy` namespace handles | `some-stripe` | `BostaClient` (`Arc<BostaCore>`) + `client.deliveries()`, `client.pickups()`, `client.geo()` | Zero-clone ergonomics (`Gate G-Borrow`), cheap sharing across Axum and Actix-Web state extractors. |
| `ProviderConformanceSuite` + `MockServer` (`wiremock`) | `some-payment-testing`, `some-moyasar` | `CarrierConformanceSuite` + `BostaMockServer` | Verifies offline wire behavior, canary secret redaction, and cross-carrier contract parity. |

### Resolving the Rust 2024 Async Trait Dispatch Dilemma (`async-trait` vs AFIT and RPITIT)

A pivotal Rust 2024 design choice governs `some-delivery-core`: native `async fn` in traits (AFIT) and return-position `impl Trait` in traits (RPITIT) remain non-`dyn`-compatible on stable Rust. Although AFIT stabilized in Rust 1.75 and Edition 2024 shipped in Rust 1.85, a trait declaring `async fn book(&self, ...)` still cannot be stored inside `HashMap<CarrierId, Arc<dyn DeliveryProvider>>` without compiler errors or `Send`-bound friction on multithreaded Tokio work-stealing executors.

In a multi-carrier orchestrator modeled on `some-payment`, open extensibility is foundational: `some-payment` explicitly ships a `custom_provider` example so downstream applications can register custom `PaymentProvider` implementations dynamically alongside Stripe, Paymob, and Moyasar. Closed `enum` dispatch only fits when the carrier set is fixed inside one crate; once external plugins or runtime-configured carriers enter `CarrierRegistry`, dynamic dispatch via trait objects (`Arc<dyn DeliveryProvider>`) becomes the right tool.

Splitting dispatch across crate boundaries gives you the best of both worlds. Inside `some-bosta`, expose native Rust 2024 `async fn` methods directly on concrete `Copy` service handles (`DeliveriesService<'a>`, `PickupsService<'a>`, `GeoService<'a>`), incurring zero per-call future boxing for direct SDK consumers. Inside `some-delivery-core`, define `DeliveryProvider` and optional capability traits (`PickupCapability`, `RatingCapability`, `GeoDirectoryCapability`) with `#[async_trait::async_trait]` (or manual `Pin<Box<dyn Future<Output = Result<T, DeliveryError>> + Send + '_>>` signatures to eliminate proc-macro compile overhead). Because every carrier operation crosses TCP/TLS network boundaries measured in tens of milliseconds, a single boxed future allocation is negligible compared to unlocking `Arc<dyn DeliveryProvider>`, runtime `CarrierRegistry`, `FallbackChain`, and third-party carrier plugins.

## Deep Analysis of the Bosta API Surface

A resilient `some-bosta` SDK must account not only for Bosta's documented happy paths, but also for its split across API generations, its strict Egyptian logistics validation rules, and wire-level inconsistencies observed across live integrations.

### API Families, Hosts, and Regional Boundaries

| API Surface | Base URL(s) | Auth Mechanism | Idempotency & Bulk Behavior | Regional & Product Scope |
| :--- | :--- | :--- | :--- | :--- |
| **Core Shipping API v2** (Primary target) | Prod: `https://app.bosta.co/api/v2`, Staging: `https://stg-app.bosta.co/api/v2` | `Authorization: <API_KEY>` (raw, no `Bearer`); Login JWT for admin onboarding only | No native idempotency header; bulk endpoint `POST /deliveries/bulk?apiVersion=1` returns `errorCode: 1061` on batch failures | Domestic last-mile Egypt (`EG`), COD, CRP, Exchange, Cash Collection, Pickups, AWB, Pricing |
| **Bosta Fulfillment API v1** (Opt-in feature `fulfillment`) | Prod: `https://api-fulfillment.bosta.co/api/v1` | Separate Fulfillment Dashboard API key via `Authorization: <API_KEY>` (some legacy routes use `x-api-key`) | Native per-order body idempotency via `uniqueOrderReference`; `smart: true` enables partial-success bulk creation (`false` = all-or-nothing 400) | Warehoused inventory (`GET /inventory/products`), exact SKU matching, Purchase Orders, Fulfillment Orders (`POST /orders/bulk`) |
| **Legacy Shipping API v1** (Deprecated / avoid) | `https://app.bosta.co/api/v1` | Raw `Authorization: <API_KEY>` | Targeted by official SDKs (`bosta-php`, `bosta-nodejs`, `bosta-python`), last updated 2020-2021 | Superseded by v2; some older wrappers still reference legacy paths such as `GET /deliveries/awb/{id}` |
| **KSA / International Express & Bosta Box** (Caveat) | Partially exposed via v2 international order reads and regional integrations | Account-scoped API key | Public v2 address docs currently cover **only Egypt** (`60e4482c7cb7d4bc4849c4d5`); KSA `countryId` and cross-border schemas are not published in public v2 guides | Bosta operates KSA integrations (e.g., Salla app with SAR 5,000 item cap / SAR 375 insurance cap) and Bosta Box cross-border imports to Egypt |

Watch for one transport security quirk in Bosta's documentation: both Bosta's API-key cURL snippet and its Stoplight reference header show plaintext `http://app.bosta.co/api/v2`. The `some-bosta` client should enforce **HTTPS-only** (`https://app.bosta.co/api/v2` and `https://stg-app.bosta.co/api/v2`) and reject non-HTTPS base URLs unless an explicit test-only flag is enabled for local `wiremock` servers.

### Authentication Regimes and API Key Scope Isolation

Bosta Core API v2 uses two distinct authentication regimes alongside three API key permission scopes. For production integrations, merchants generate named **Business API Keys** inside the Bosta Business Dashboard (*Settings > API Integration* behind a phone OTP confirmation flow); the secret is displayed once and can later be enabled, disabled, or deleted. Every request passes that key verbatim in the `Authorization` header with **no `Bearer ` prefix** (`Authorization: <YOUR_API_KEY>`) alongside `Content-Type: application/json`. Third-party connector documentation notes that invalid or refused keys -- including mistakenly prefixed `Bearer ` values -- return HTTP `401` with `errorCode: 1028`.

Separately, Bosta exposes an **Admin Login JWT** route (`POST /api/v2/users/login` with `{ "email", "password" }`) returning `{ "success": "true", "token": "Bearer ..." }`. Two details stand out: the official example encodes `"success"` as a JSON string `"true"` rather than a boolean, and this login token *does* carry a `Bearer ` prefix. Integration guides strongly advise against storing account passwords in backend systems and emphasize enabling 2FA on admin accounts; isolate login and merchant registration endpoints behind an opt-in `onboarding` Cargo feature so production shipping clients never hold admin passwords.

| API Key Scope | Allowed HTTP Methods | Representative Operations | Operational Gateway Caveat |
| :--- | :--- | :--- | :--- |
| **Read Only (Viewer)** | `GET` only | View delivery, list pickup locations, list pickups, cities/zones/districts, shipping and insurance fee estimates, `pickups/creationValidity` | **Conflicting reports on read-only `POST` endpoints:** `POST /deliveries/search`, `POST /deliveries/mass-awb`, and product listing mutate no server state; Analify's proxy docs note read-only tokens work on `search`/`count`, whereas AnythingMCP's live Bosta guide warns Bosta's API may refuse `POST` calls under Read Only keys and recommends Read/Write. |
| **Read / Write (Editor)** | `GET`, `POST`, `PUT`, `PATCH` (no `DELETE`) | Create, bulk-create, and update deliveries; print AWBs; search deliveries; create/update pickup locations and pickup requests | Recommended default for everyday e-commerce order fulfillment under least privilege. |
| **Full Access** | All HTTP methods including `DELETE` | Terminate (cancel) delivery, delete pickup request, delete pickup location, deactivate business admin | Grants irreversible destructive control; should be explicitly isolated in SDK type signatures. |

Borrowing `some-moyasar`'s compile-time `SecretKey`/`PublishableKey` typestate isolation, `some-bosta` can parameterize `BostaClient<S: Scope>` across `ReadOnly`, `ReadWrite`, and `FullAccess` (plus a runtime-checked wrapper for `some-delivery`). Destructive methods such as `terminate()` and `delete_pickup()` then exist only on `BostaClient<FullAccess>`, preventing accidental deployment of over-privileged keys.

### Complete Bosta API v2 Endpoint Taxonomy

Synthesizing Bosta's official How-To guides (`docs.bosta.co`) with third-party v2 drivers and API mirrors (`shipbridge-bosta`, Analify Core API docs, Wasla Bosta-compatible API docs, and AnythingMCP) yields the complete operational surface for `some-bosta`. Endpoints inferred solely from third-party mirrors or connectors rather than official Bosta How-To pages are explicitly flagged for Staging Swagger verification.

| Domain | Operation | Method & Path (relative to `/api/v2`) | Minimum Scope | Source Basis & Key Constraints |
| :--- | :--- | :--- | :--- | :--- |
| **Deliveries** | Create single delivery | `POST /deliveries?apiVersion=1` | Read/Write | Official docs; query `apiVersion=1` required; returns `_id`, `trackingNumber`, `state`. |
| **Deliveries** | Bulk create deliveries | `POST /deliveries/bulk?apiVersion=1` | Read/Write | Official docs; batch validation failures return `errorCode: 1061`. |
| **Deliveries** | Get delivery by tracking | `GET /deliveries/business/{trackingNumber}` | Read Only | Third-party API mirror & MCP docs; returns `state`, `maskedState`, type; avoid tight polling. |
| **Deliveries** | Tracking timeline | `GET /deliveries/{tracking}/tracking` | Read Only | Third-party driver (`shipbridge-bosta`); chronological fallback timeline. |
| **Deliveries** | Search deliveries | `POST /deliveries/search` | Read/Write* | Third-party mirrors & drivers; supports `trackingNumbers`, phone, `businessReference`, type, `dateRangeStates`, `dateRangeStart`, `dateRangeEnd`, `search`, `page`, `limit`, `sortBy` (*Read-Only POST caveat). |
| **Deliveries** | Count deliveries | `POST /deliveries/count` | Read/Write* | Third-party mirror (Analify); returns count for search filters. |
| **Deliveries** | Update delivery | `PUT /deliveries/business/{trackingNumber}` | Read/Write | Third-party mirrors & SDKs; edits `cod`, address, `receiver`, `notes`, `specs`, `allowToOpenPackage`; allowed only in pre-completion states (`10, 11, 20, 21, 22, 24, 30, 41, 47`). |
| **Deliveries** | Terminate delivery | `DELETE /deliveries/business/{trackingNumber}/terminate` | Full Access | Irreversible; third-party drivers vary between `/deliveries/business/{trackingNumber}/terminate`, `/deliveries/business/{id}/terminate`, and `/deliveries/{id}` -- verify exact v2 path on Staging. |
| **AWB Labels** | Print mass / single AWB | `POST /deliveries/mass-awb` | Read/Write* | Official docs; CSV `trackingNumbers` or `ids`, `requestedAwbType` (`A4`/`A6`), `lang` (`ar`/`en`); `<= 50` Base64 PDF, `51-1,000` async email ZIP. |
| **AWB Labels** | Legacy single AWB | `GET /deliveries/awb/{deliveryId}` | Read Only | Third-party driver (`shipbridge-bosta`); legacy single-ID retrieval. |
| **Geography** | List cities | `GET /cities?countryId={countryId}` | Public / Read | Official docs; Egypt `countryId = 60e4482c7cb7d4bc4849c4d5`; returns `_id`, bilingual names, `code` (`EG-01`), `sector`, `hub`, availability. |
| **Geography** | City zones & districts | `GET /cities/{cityId}/zones`, `GET /cities/{cityId}/districts` | Public / Read | Official docs; single-city lookup (`bosta_get_city`) also referenced in MCP docs -- verify `/cities/{cityId}` on Staging. |
| **Geography** | List all districts | `GET /cities/getAllDistricts?countryId={countryId}` | Public / Read | Official docs; single-call country hierarchy ideal for weekly caching. |
| **Pickup Locations** | CRUD & default location | `PUT /businesses/{businessId}` (onboarding); `/pickup-locations/{id}` & `/default` (verify) | Read / RW / Full | Official docs confirm `PUT /businesses/{businessId}` with `pickupAddress[]`; Wasla compat & MCP docs reference `/pickup-locations` CRUD and `/default` -- verify on Staging. |
| **Pickups** | List / Search / Get / Points | `GET /pickups`, `/pickups/search`, `/pickups/{pickupId}`, `/pickups/{pickupId}/points` | Read Only | Third-party mirror (Analify) & MCP docs; returns `_id`, `puid`, slot, state, contact, assigned courier. |
| **Pickups** | Available dates & validity | `GET /pickups/available-dates`, `GET /pickups/creationValidity` | Read Only | Third-party mirror (Analify) & MCP docs; excludes Fridays/holidays; `creationValidity` returns `{ valid: boolean }`. |
| **Pickups** | Create / Update / Cancel | `POST /pickups`, `PUT /pickups/{pickupId}`, `DELETE /pickups/{pickupId}` | RW / Full | Official docs (`POST /pickups`) + Analify mirror; max 1 pickup per location/day; recurring via `repeatedData`. |
| **Pricing** | Shipping fee calculator | `GET /pricing/shipment/calculator` | Read Only | Third-party mirrors (Analify, Wasla); query `pickupCity`, `dropOffCity`, `cod`, `type`, `size` -> EGP delivery fee, COD fee, VAT, total. |
| **Pricing** | Insurance fee calculator | Insurance estimator endpoint (verify exact path on Staging) | Read Only | Referenced in Analify & MCP docs (`bosta_estimate_insurance_fee`); estimates insurance fee for declared EGP goods value. |
| **Analytics & Products** | Dashboard counters & catalogue | `GET /deliveries/analytics/total-deliveries`, `GET /analytics/*`; products listing via `POST` (verify path) | Read / RW* | Analify mirror documents 5 analytics routes; MCP & Analify note product catalogue listing uses `POST`. |
| **Onboarding** | Register, OTP & Business | `POST /users/business/admin`, `/users/business-admin/phone/verify`, `/confirm`, `POST /businesses`, `POST /users/login` | Public / JWT | Official docs; isolate behind opt-in `onboarding` feature flag. |

Third-party documentation also reveals dashboard-internal ticket endpoints (`GET /tickets/business/elk`, `POST /tickets/create-for-multiple-deliveries`, `POST /tickets/business/{_id}/conversations`) reverse-engineered from Bosta's web frontend bundle rather than Bosta's public `api.yaml`. Exclude undocumented frontend-bundle routes from `some-bosta`'s public API to avoid unannounced breaking changes.

### Deliveries Domain Deep Dive: Order Types, Address Inversions, and Wire Quirks

Bosta defines four merchant-creatable order types (alongside `RTO`, `SIGN_AND_RETURN`, and fulfillment `FXF_SEND` seen in webhooks and calculators) and reverses which address object is mandatory depending on shipment direction.

| Order Type | Numeric Code | Webhook / Calc String | Required Customer Address | `businessLocationId` Role | COD & Validation Rules |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Deliver** | `10` | `SEND` | `dropOffAddress` | Origin pickup hub (defaults to account default) | Optional COD `0` to `30,000 EGP` (`errorCode: 3007`). |
| **Cash Collection** | `15` | `CASH_COLLECTION` | `pickupAddress` | Account location context | Positive `cod` mandatory (`3006`), max `30,000 EGP` (`3007`); non-printable AWB. |
| **CRP (Customer Return)** | `25` | `CUSTOMER_RETURN_PICKUP` | `pickupAddress` | Destination warehouse for returned parcel | Accepts **only refund COD values** (`3005`), max `30,000 EGP` (`3008`); non-printable AWB. |
| **Exchange** | `30` | `EXCHANGE` | `dropOffAddress` | Origin/return warehouse | Delivers new item and returns old item simultaneously. |

If `businessLocationId` is omitted and the merchant has no default pickup location configured, Bosta rejects the request with `errorCode: 1073`. Encoding these four workflows in Rust as a tagged enum (`BostaOrderKind::Deliver`, `BostaOrderKind::CashCollection`, `BostaOrderKind::CustomerReturn`, `BostaOrderKind::Exchange`) prevents most invalid address-direction and COD mismatches at compile time rather than discovering `3005` or `3006` errors in production.

Beyond basic creation, four Bosta-specific delivery mechanics require explicit SDK guards:

1. **Prepaid / Escrow Splitting (`escrowInfo.amountToBeCollected`):** Lets merchants collect part of an order total online via a payment link before delivery. Crucially, the prepaid amount is a **subset of `cod`, not an extra charge added on top**. Once paid by the customer, Bosta deducts it from `cod` so the courier ("Star") collects only the remaining balance, while unpaid links leave the full `cod` collectible on delivery; the builder should enforce `escrow_amount <= cod` pre-flight.
2. **Open-Package Inspection (`allowToOpenPackage: true`):** Requires a `deliveryImages` array containing an entry with `"type": "ALLOW_TO_OPEN_THE_PACKAGE"` and **1 to 10 photo URLs** (`errorCode: 2150` if missing, `2151` if malformed), and forbids mixing Bosta dashboard uploads with external URLs in the same type (`2152`).
3. **FlexShip:** Protects merchants from refusal losses by charging a variable service fee to refusing customers at the door, and is permitted only when `allowToOpenPackage` is enabled.
4. **Goods Insurance (`goodsInfo`):** Must be populated properly because omitting it disables Bosta's insurance calculation altogether.

A particularly subtle wire quirk affects **package sizing (`specs.packageType` vs `specs.size`)**. Bosta's official How-To prose states `packageType` must be `"SMALL"`, `"MEDIUM"`, `"LARGE"`, `"Light Bulky"`, or `"Heavy Bulky"`, yet the JSON code block directly underneath on the same official page sends `"packageType": "Small"` in title case. Meanwhile, third-party workflow templates (Dragify) send `"specs": { "packageType": "Parcel", "size": "MEDIUM", "packageDetails": { ... } }`, and `GET /pricing/shipment/calculator` accepts `size` as `"Normal"`, `"Light Bulky"`, or `"Heavy Bulky"` (with WooCommerce Bosta plugins mapping Small/Medium to `"Normal"` for quotes and X-Large/XX-Large to `"LARGE"` on creation). The SDK should therefore keep `CreatePackageSpecs` distinct from `CalculatorPackageSize`, verify the exact accepted v2 `specs` schema against Staging Swagger before freezing serialization, and use case-insensitive deserialization on responses.

#### Bimodal Air Waybill (AWB) Printing

Bosta's label printing endpoint (`POST /api/v2/deliveries/mass-awb`) follows a bimodal sync/async contract that should be typed as an explicit Rust enum rather than a raw string. The request accepts either `trackingNumbers` as a **comma-separated string** (e.g., `"77873113,77873114"`) or `ids` -- if both are passed, `ids` is silently ignored -- alongside `requestedAwbType` (`"A4"` standard or `"A6"` Zebra thermal) and `lang` (`"ar"` or `"en"`), up to a maximum of **1,000 AWBs** per request. CRP (`25`), Cash Collection (`15`), and already-finished orders are not printable. For **50 or fewer** shipments, Bosta returns a Base64-encoded PDF synchronously inside `data`; for **51 to 1,000** shipments, Bosta returns `{ "success": true, "message": "AirwayBill will be exported to your email!" }` and emails a `.zip` archive containing 100 AWBs per file. Modeling this as `enum AwbResult { Base64Pdf(String), DispatchedToEmail { message: String } }` (with `.decode_pdf_bytes()` and an optional client-side chunker that splits batches above 50 into sequential 50-item synchronous requests when immediate thermal printing is needed) protects callers from unexpected response shapes.

### Geography, Addressing, and Pickup Constraints

Unlike postal-code-driven Western carriers, Bosta routes strictly on its proprietary Egypt city/zone/district directory. Passing free-text city or neighborhood strings without aligning to Bosta's official IDs triggers validation failures (`3001` City Not Found, `3002` Zone Not Found, `3003` District Not Found, `3004` Street Code Not Found, `3009` city/zoneId/districtId required). Bosta documents two valid address formats: Format 1 (preferred) supplies exact `city` name + `districtId` (from `/cities/{cityId}/districts` or `/cities/getAllDistricts`) + optional `zoneId`; Format 2 supplies `city` + `cityId` + `districtName` + optional `zoneId`. Both formats accept optional `secondLine`, `buildingNumber`, `floor`, `apartment`, and `isWorkAddress` (default `false`), and enforce a minimum length on `firstLine` (strictly more than 5 characters in the address formatting guide; at least 5 characters in the pickup-location guide -- validating `> 5` characters satisfies both).

Each district returned by `GET /cities/getAllDistricts?countryId=60e4482c7cb7d4bc4849c4d5` includes Arabic and English names (`zoneName`/`zoneOtherName`, `districtName`/`districtOtherName`), `coverage` (e.g., `"BOSTA"`), and explicit `pickupAvailability` and `dropOffAvailability` booleans. Following live WooCommerce Bosta plugins, `some-bosta` should provide an optional cached `GeoDirectory` (e.g., weekly TTL) that validates `dropOffAvailability` pre-flight and supports bilingual lookup for checkout UIs.

Pickup scheduling (`POST /pickups`) carries equally strict operational boundaries that should be paired with pre-flight checks against `GET /pickups/creationValidity` and `GET /pickups/available-dates`. Bosta permits at most **one pickup request per `businessLocationId` per calendar day** and rejects bookings on **Fridays, public holidays, or after the daily cut-off**. Recurring schedules are configured via `repeatedData: { repeatedType: "One Time" | "Daily" | "Weekly", days: [...] }`. Note one wire inconsistency across existing SDKs: Bosta's official PHP and Python SDKs pass `scheduledTimeSlot` as `"10:00 to 13:00"` or `"13:00 to 16:00"`, whereas the third-party `.NET` SDK (`Bosta.Net`) passes `"10:00-13:00"`. Defining `PickupTimeSlot` as an enum (`Morning10To13`, `Afternoon13To16`, `Custom(String)`) and verifying the accepted v2 literal on Staging prevents subtle scheduling failures.

### Pricing, Published Egypt Rate Card, and Rate-Shopping Economics

Bosta supports account-specific live quoting via `GET /pricing/shipment/calculator` (returning delivery fee, COD fee, VAT, and total in EGP) plus an insurance fee estimator, alongside a published Pay-As-You-Go Egypt rate card.

#### Key Operational & Financial Limits

| Constraint | Value | Notes |
| :--- | :--- | :--- |
| **Max COD / Refund Cap** | `30,000 EGP` (`3,000,000` piastres) | Enforced via errors `3007` and `3008` |
| **Egypt Standard VAT** | `14%` | Applied on top of published pre-VAT rates |
| **Sync PDF / Max AWB Batch** | `50` sync / `1,000` max | Batches `> 50` exported asynchronously via email ZIP |
| **Webhook Source IPs** | `2` published IPs | `34.89.199.241` and `35.246.223.19` |

#### Bosta Published Pay-As-You-Go Egypt Rate Card (Pre-VAT & Est. +14% VAT in EGP)

| Service / Parcel Tier | Cairo (Pre-VAT / +14% VAT) | Alex (Pre-VAT / +14% VAT) | Delta-Canal (Pre-VAT / +14% VAT) | Upper-RedSea (Pre-VAT / +14% VAT) | Cairo -> Upper Spread |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **RTO / Cash Collection** *(Flat National)* | 92 / 104.88 | 92 / 104.88 | 92 / 104.88 | 92 / 104.88 | 0.0% |
| **Deliver (Small & Medium)** | 102 / 116.28 | 108 / 123.12 | 116 / 132.24 | 131 / 149.34 | +28.4% |
| **CRP (Customer Return)** *(Flat National)* | 113 / 128.82 | 113 / 128.82 | 113 / 128.82 | 113 / 128.82 | 0.0% |
| **Exchange** | 118 / 134.52 | 123 / 140.22 | 132 / 150.48 | 146 / 166.44 | +23.7% |
| **Light Bulky** | 207 / 235.98 | 213 / 242.82 | 221 / 251.94 | 236 / 269.04 | +14.0% |
| **Heavy Bulky** | 595 / 678.30 | 646 / 736.44 | 726 / 827.64 | 876 / 998.64 | +47.2% |

Two pricing dynamics directly inform SDK architecture. First, Bosta applies flat nationwide tariffs to reverse logistics (`RTO/Cash Collection` at 92 EGP and `CRP` at 113 EGP before VAT across every zone), whereas forward delivery scales `+28.4%` from Cairo (102 EGP) to Upper Egypt and the Red Sea (131 EGP), and `Heavy Bulky` scales `+47.2%` (595 EGP to 876 EGP). Industry calculators and comparisons confirm those published Pay-As-You-Go figures are pre-VAT -- Egypt's standard indirect VAT rate on goods and services is 14% -- and older third-party comparisons citing prior lower tiers (such as 87/107/112 EGP) demonstrate that published tariffs shift over time and must never be hardcoded as fixed SDK constants. Second, checkout quoting happens under tight latency budgets: mirroring live WooCommerce Bosta plugins and third-party Egyptian multi-carrier Go/PHP libraries (`couriers-eg-go` and `laravel-couriers-eg`), `some-bosta` should pair `GET /pricing/shipment/calculator` with an optional TTL cache (e.g., 12 hours), while `some-delivery` supports both live carrier quotes and merchant-supplied offline contract rate cards computed strictly in integer piastres (`102 EGP = 10_200` piastres).

### Webhooks, Polymorphic State Machine, and NDR Exceptions

Bosta's webhook model is one of the highest-risk integration surfaces, introducing four pitfalls that `some-bosta` should absorb at the SDK layer:

1. **No cryptographic HMAC signature:** Unlike Stripe (`Stripe-Signature`), Paymob (HMAC-SHA512), EasyPost (`X-Hmac-Signature`), or Shippo (`Shippo-Auth-Signature`), Bosta authenticates callbacks via a dashboard-configured custom header key/value pair, per-delivery `webhookCustomHeaders` (e.g., `{"Authorization": "Basic abc123"}`), or a query-string token. `some-bosta` should adopt `some-moyasar`'s `ConstantTimeSecretVerifier` double-HMAC-SHA256 design (`subtle::ConstantTimeEq`) to mitigate both timing side channels and secret-length leakage, fail closed whenever a secret is empty or absent (`SEC-01`), and expose an optional source-IP verifier checking Bosta's published whitelisted IPs (`34.89.199.241` and `35.246.223.19`).
2. **Webhooks fire only on status transitions, never on order creation:** Applications must record the initial `Created` (`10`) state from the synchronous `POST /deliveries` response rather than waiting for an inbound creation event.
3. **Wire-type inconsistencies in webhook JSON:** Bosta's schema table labels `trackingNumber` as `String`, yet the example payloads directly beneath transmit `"trackingNumber": 48089608` as a JSON integer. Likewise, `timeStamp` arrives in Unix milliseconds (`1689252908261`), `deliveryPromiseDate` uses non-ISO `DD-MM-YYYY` (`"13-07-2023"`), `cod` appears only in the `Delivered` (`45`) state, `isConfirmedDelivery` acts as a boolean proof-of-delivery flag, and `exceptionReason`/`exceptionCode` appear only in `Exception` (`47`).
4. **Polymorphic state codes (`22` and `41`):** State `41` ("Picked up") means **"Out for delivery"** on `SEND` and `FXF_SEND` orders, but **"Out for return"** on `CRP`, `RTO`, and `EXCHANGE` orders; similarly, state `22` ("Picking up from consignee") means **"Out for pickup"** on `CRP` versus **"Out for exchange"** on `EXCHANGE`. Mapping `state` without `type` produces corrupted customer notifications.

#### Lifecycle Flow & Polymorphic Disambiguation (`22` and `41`)

```mermaid
flowchart LR
    S1["01 Creation & Collection<br/>10 · 11 · 20 · 21 · 23"]
    P22{"Code 22<br/>Picking up from consignee"}
    S2["02 Hub & Transit<br/>24 · 25 · 30 · 40"]
    P41{"Code 41<br/>Picked up from hub"}
    S3["03 Terminal Completion<br/>45 Delivered · 46/60 Returned<br/>48/49 Cancelled · 104 Archived"]
    S4["04 Exceptions, Holds & Loss<br/>47 Exception · 102 Investigation<br/>103 ActionRequired · 105 OnHold<br/>100 Lost · 101 Damaged"]

    S1 --> P22
    P22 -->|"CRP"| U22A["Unified::OutForPickup"]
    P22 -->|"EXCHANGE"| U22B["Unified::OutForExchange"]
    U22A --> S2
    U22B --> S2
    S1 --> S2
    S2 --> P41
    P41 -->|"SEND / FXF_SEND"| U41A["Unified::OutForDelivery"]
    P41 -->|"CRP / RTO / EXCHANGE"| U41B["Unified::OutForReturn"]
    U41A --> S3
    U41B --> S3
    S2 -.->|"NDR / 3-strike / Loss"| S4
    U41A -.->|"NDR"| S4
    U41B -.->|"3-strike return fail -> 103"| S4
```

#### Complete Bosta 23-State Normalization Matrix

| Stage | Code | Bosta State Name | Dashboard Label | Applicable Order Types | `UnifiedTrackingStatus` | Flags |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| 01 Creation | `10` | Pickup requested | New | All except `CASH_COLLECTION` | `Created` | `PUT OK` |
| 01 Creation | `11` | Waiting for route | In progress | `CASH_COLLECTION` | `Created` | `PUT OK` |
| 01 Creation | `20` | Route Assigned | In progress | All Types | `PickupScheduled` | `PUT OK` |
| 01 Creation | `21` | Picked up from business | Picked up | `SEND`, `EXCHANGE` | `PickedUp` | `PUT OK` |
| 01 Creation | `22` | Picking up from consignee | Heading to customer | `CRP`, `EXCHANGE` | `OutForPickup` (`CRP`) / `OutForExchange` (`EXCHANGE`) | `POLY`, `PUT OK` |
| 01 Creation | `23` | Picked up from consignee | Picked up | `CRP`, `EXCHANGE` | `PickedUp` | None |
| 02 Transit | `24` | Received at warehouse | In progress | All except `CASH_COLLECTION` | `InTransit` | `PUT OK` |
| 02 Transit | `25` | Fulfilled | Fulfilled | `FXF_SEND` | `InTransit` | None |
| 02 Transit | `30` | In transit between Hubs | In progress | All except `CASH_COLLECTION` | `InTransit` | `PUT OK` |
| 02 Transit | `40` | Picking up | Heading to customer | `CASH_COLLECTION` | `OutForDelivery` | None |
| 02 Transit | `41` | Picked up | Heading to customer / Heading to you | All except `CASH_COLLECTION` | `OutForDelivery` (`SEND`, `FXF_SEND`) / `OutForReturn` (`EXCHANGE`, `CRP`, `RTO`) | `POLY`, `PUT OK`* |
| 03 Terminal | `45` | Delivered | Successful | `SEND`, `FXF_SEND`, `CASH_COLLECTION` | `Delivered` | `TERM` |
| 03 Terminal | `46` | Returned to business | Successful | `EXCHANGE`, `CRP`, `RTO` | `Returned` | `TERM` |
| 03 Terminal | `60` | Returned to stock | Returned | `FXF_SEND` | `Returned` | `TERM` |
| 03 Terminal | `48` | Terminated | Terminated | All Types | `Cancelled` | `TERM` (3-strike auto) |
| 03 Terminal | `49` | Canceled | In progress | All Types | `Cancelled` | `TERM` |
| 03 Terminal | `104` | Archived | Archived | All except `CASH_COLLECTION` | `Archived` | `TERM` |
| 04 Exception | `47` | Exception | In progress | All Types | `Exception` | `PUT OK` |
| 04 Exception | `102` | Investigation | In progress | All Types | `Exception` | None |
| 04 Exception | `103` | Awaiting your action | Awaiting your action | `EXCHANGE`, `CRP`, `RTO` | `ActionRequired` | 3-strike return fail |
| 04 Exception | `105` | On hold | In progress | All except `CASH_COLLECTION` | `OnHold` | None |
| 04 Exception | `100` | Lost | Unsuccessful | All Types | `Lost` | `TERM` |
| 04 Exception | `101` | Damaged | Unsuccessful | All except `CASH_COLLECTION` | `Damaged` | `TERM` |

*\*Mutability subtlety on state `41`: third-party integration sources diverge slightly -- the AnythingMCP connector guide lists `41` among update-eligible states (`10, 11, 20, 21, 22, 24, 30, 41, 47`), whereas the Crates Shipping WooCommerce plugin notes updates apply "until the parcel is out for delivery". Expose an `.is_likely_mutable()` advisory method on `BostaDeliveryState` instead of hard-blocking `PUT` calls client-side, letting Bosta's API remain authoritative. Also note Bosta's two automated three-strike transitions: **`48` (Terminated)** after three failed attempts to pick up a return or collect payment from the consignee, and **`103` (Awaiting your action)** after three failed attempts to return a parcel to the business.*

#### Non-Delivery Reason (NDR) Exception Codes (24 Distinct Codes)

| Exception Code | Leg / Context | Bosta Exception Reason (NDR) | Normalized `some-delivery` Actionability |
| :---: | :--- | :--- | :--- |
| `1` | Forward | Retry delivery -- customer is not in the address | Auto-retry scheduled |
| `2` | Forward | Retry delivery -- customer changed the address | Update address via `PUT` |
| `3` | Forward | Postponed -- customer requested postponement for another day | Postponed / wait |
| `4` | Forward | Cancellation -- customer wants to open the shipment | Policy / `allowToOpenPackage` mismatch |
| `5` | Forward | Waiting for data modification -- address or phone not clear/wrong | **Merchant action required** (`PUT` fix) |
| `6` | Forward | Cancellation -- cancellation of delivery at request of sender | Sender-initiated cancellation |
| `7` | Forward | Customer is not answering | Contact customer / retry |
| `8` | Forward | Cancellation -- customer refuses to receive shipment | Refusal (triggers FlexShip fee if enabled) |
| `12` | Forward | Cancellation -- delivery address outside Bosta coverage area | Out of coverage; reroute carrier |
| `13` | Forward | Waiting for data modification -- address not clear | **Merchant action required** (`PUT` address) |
| `14` | Forward | Waiting for data modification -- wrong phone number | **Merchant action required** (`PUT` phone) |
| `20` | Return | Retry return -- business changed the address | Update business return address |
| `21` | Return | Postponed -- business requested postponement for another day | Postponed return |
| `22` | Return | Waiting for data modification -- business address/phone wrong | **Merchant action required** |
| `23` | Return | Business is not answering | Operational alert |
| `24` | Return | Business refused to receive shipment | Operational alert / dispute |
| `25` | Return | Retry return -- business is not in the address | Operational alert |
| `26`-`30` | Return | `26` Damaged, `27` Empty, `28` Incomplete, `29` Does not belong to business, `30` Opened while it should not | **Claim / damage dispute workflow** |
| `100` | Forward & Return | Bad weather | Force majeure / transient delay |
| `101` | Forward & Return | Suspicious consignee | Fraud / risk review |

Defining `BostaExceptionCode` as a `#[non_exhaustive]` Rust enum with an `Unknown(u32)` variant guarantees forward-compatible webhook ingestion if Bosta adds new NDR codes later.

### Response Envelopes, Error Catalog, Rate Limits, and the Idempotency Gap

Bosta wraps v2 responses in `{ "success": true, "message": "...", "data": T }` on success and `{ "success": false, "message": "...", "errorCode": <u32>, "data": null }` on failure. Because Bosta can return HTTP `400` for domain "not found" errors (`errorCode: 1066`, "Delivery not found") and HTTP `200` with `"success": false` in older code paths, the HTTP client must always parse both HTTP status and the JSON `success`/`errorCode` envelope rather than relying exclusively on `reqwest::Response::error_for_status()`.

| Bosta `errorCode` | Observed HTTP Status | Bosta Error Message / Meaning | Retryable (Transient)? | `some-delivery` Normalized `DeliveryError` |
| :---: | :---: | :--- | :---: | :--- |
| `429` | `429` / `400` | Rate limit exceeded; live third-party sync logs show HTTP `400` with `"errorCode": 429, "retryAfter": 156` | **Yes** (honor `retryAfter`) | `DeliveryError::RateLimited { retry_after }` |
| `1028` | `401` | Invalid, expired, or refused API key | No | `DeliveryError::Authentication` |
| `1061` | `400` | Bulk create failure: some deliveries failed validation | No | `DeliveryError::BatchPartialValidation` |
| `1066` | `400` / `404` | Delivery not found | No | `DeliveryError::NotFound` |
| `1073` | `400` | Business has no pickup location configured before creating an order | No | `DeliveryError::ConfigurationRequired` |
| `2150`-`2152` | `400` | `2150` Missing images for `allowToOpenPackage`; `2151` Invalid image URL; `2152` Mixed dashboard and external links | No | `DeliveryError::Validation` |
| `3001`-`3004`, `3009` | `400` | `3001` City, `3002` Zone, `3003` District, `3004` Street Code not found; `3009` city/zoneId/districtId required | No | `DeliveryError::InvalidAddress` |
| `3005`-`3008` | `400` | `3005` CRP refund COD only; `3006` COD required for Cash Collection; `3007`/`3008` COD/Refund COD exceeds `30,000 EGP` | No | `DeliveryError::Validation` |

Two undocumented operational gaps deserve deliberate mitigation. First, neither Bosta Core API v2 nor Fulfillment API v1 publishes explicit numeric rate-limit ceilings, yet live Bosta v2 sync jobs encounter `errorCode: 429` with `retryAfter` values exceeding two minutes (`156` seconds). The retry engine should honor both the HTTP `Retry-After` header and JSON body `retryAfter` field, applying jittered exponential backoff exclusively to safe `GET` and search reads while refusing to auto-retry ambiguous timeouts on non-idempotent `POST /deliveries`. Second, while Bosta Fulfillment API v1 offers native body idempotency via `uniqueOrderReference` on `POST /orders/bulk`, **Bosta Core API v2 documents no idempotency header or deduplication key on `POST /deliveries?apiVersion=1`**. Because every created order incurs a shipping fee, blind retries after connection timeouts risk duplicate parcels. `some-delivery`'s `IdempotencyBoundary` closes this gap by writing an `InFlight` lease in `IdempotencyStore`, sending the deterministic idempotency token inside Bosta's `businessReference`, and querying `POST /deliveries/search` by `businessReference` upon timeout recovery before deciding whether to submit again.

## Designing the Standalone `some-bosta` Microkernel Crate

Mirroring `some-stripe`, `some-moyasar`, and `some-paymob`, `some-bosta` should ship as a standalone `#![forbid(unsafe_code)]` Rust 2024 crate with fine-grained Cargo feature gates so serverless workloads (AWS Lambda, Cloudflare Workers, or lean microservices) compile only the domains they actually invoke.

### Cargo Feature Matrix

| Feature Flag | Default | Key Dependencies Added | Modules & Capabilities Exposed |
| :--- | :---: | :--- | :--- |
| `default` | **Yes** | `reqwest`, `serde`, `thiserror`, `secrecy`, `zeroize` | `core`, `deliveries`, `pickups`, `geo`, `pricing`, `webhooks`, `rustls-tls` |
| `core` | **Yes** | `reqwest`, `serde`, `serde_json`, `secrecy`, `zeroize`, `thiserror` | `BostaClient<S>`, `BostaConfig`, `BostaEnvironment` (`Production`, `Staging`, `Custom`), `ApiKeyScope` typestates, `MoneyEgp` (piastres), `BostaError`, retry/backoff policy |
| `deliveries` | **Yes** | `core`, `base64` | `client.deliveries()` -- Create, Bulk Create, Get, Track, Search, Count, Update, Terminate, `mass-awb` (sync PDF + async email + optional auto-chunker) |
| `pickups` | **Yes** | `core` | `client.pickups()` & `client.pickup_locations()` -- CRUD, default location, `available-dates`, `creationValidity`, recurring schedules |
| `geo` | **Yes** | `core` | `client.geo()` -- Cities, Zones, Districts, `getAllDistricts`, availability checks, optional in-memory TTL cache |
| `pricing` | **Yes** | `core` | `client.pricing()` -- Live shipment fee calculator, insurance estimator, offline `BostaRateCard` helper |
| `webhooks` | **Yes** | `core`, `hmac`, `sha2`, `subtle` | `BostaWebhookVerifier` (double-HMAC constant-time), `BostaIpAllowlist`, `BostaWebhookEvent`, `BostaStateCode`, `BostaExceptionCode`, `InMemoryDeduplicator` |
| `fulfillment` | No | `core` | `BostaFulfillmentClient` (`api-fulfillment.bosta.co/api/v1`), inventory SKU sync, `smart` bulk orders with `uniqueOrderReference` idempotency |
| `analytics` | No | `core` | `client.analytics()` & `client.products()` -- Dashboard counters, success rates, cash cycles, store product catalogue |
| `onboarding` | No | `core` | `client.onboarding()` -- User registration, phone OTP verify/confirm, business creation, JWT login |
| `some-delivery-adapter` | No | `some-delivery-core`, `deliveries`, `pickups`, `geo`, `pricing`, `webhooks` | `BostaAdapter` implementing `DeliveryProvider`, capability traits, and `BostaExt` escape hatch |
| `async-stream` | No | `core`, `futures-core` | Async `Stream` auto-pagination over `POST /deliveries/search` and `GET /pickups` |
| `test-utils` | No | `core`, `webhooks`, `wiremock` | `BostaMockServer`, deterministic JSON fixtures (integer-vs-string `trackingNumber`, bimodal AWB, 23 states, 24 NDR codes, 429 `retryAfter`) |
| `rustls-tls` / `native-tls` | `rustls-tls` | `reqwest/rustls` or `reqwest/native-tls` | Pluggable TLS backend; pure-Rust `rustls` default avoids OpenSSL cross-compilation friction |

### Production Rust Blueprint: Scoped Client, Defensive Serde, and Constant-Time Webhooks

```rust
#![forbid(unsafe_code)]

use std::fmt;
use std::marker::PhantomData;
use std::net::IpAddr;
use std::sync::Arc;
use std::time::Duration;

use hmac::{Hmac, Mac};
use secrecy::{ExposeSecret, SecretString};
use serde::{Deserialize, Deserializer, Serialize};
use sha2::Sha256;
use subtle::ConstantTimeEq;

// ---------------------------------------------------------------------------
// 1. Compile-Time API Key Scope Isolation (inspired by some-moyasar)
// ---------------------------------------------------------------------------

pub mod scope {
    pub trait Scope: Send + Sync + 'static {}
    pub trait CanWrite: Scope {}
    pub trait CanDelete: CanWrite {}

    #[derive(Debug, Clone, Copy)]
    pub struct ReadOnly;
    #[derive(Debug, Clone, Copy)]
    pub struct ReadWrite;
    #[derive(Debug, Clone, Copy)]
    pub struct FullAccess;

    impl Scope for ReadOnly {}
    impl Scope for ReadWrite {}
    impl CanWrite for ReadWrite {}
    impl Scope for FullAccess {}
    impl CanWrite for FullAccess {}
    impl CanDelete for FullAccess {}
}

#[derive(Debug, Clone)]
pub enum BostaEnvironment {
    Production, // [https://app.bosta.co/api/v2](https://app.bosta.co/api/v2)
    Staging,    // [https://stg-app.bosta.co/api/v2](https://stg-app.bosta.co/api/v2)
    #[cfg(any(test, feature = "test-utils"))]
    Custom(String),
}

pub struct BostaCore {
    http: reqwest::Client,
    base_url: String,
    api_key: SecretString, // Zeroized on drop, never logged
}

impl fmt::Debug for BostaCore {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_struct("BostaCore")
            .field("base_url", &self.base_url)
            .field("api_key", &"[REDACTED]")
            .finish()
    }
}

/// Lock-free, Arc-backed microkernel client (zero-clone namespace handles).
pub struct BostaClient<S: scope::Scope = scope::ReadWrite> {
    core: Arc<BostaCore>,
    _scope: PhantomData<S>,
}

impl<S: scope::Scope> Clone for BostaClient<S> {
    fn clone(&self) -> Self {
        Self {
            core: Arc::clone(&self.core),
            _scope: PhantomData,
        }
    }
}

impl<S: scope::Scope> BostaClient<S> {
    /// Zero-cost Copy namespace handle borrowing `&self`.
    pub fn deliveries(&self) -> DeliveriesService<'_, S> {
        DeliveriesService { client: self }
    }
}

#[derive(Clone, Copy)]
pub struct DeliveriesService<'a, S: scope::Scope> {
    client: &'a BostaClient<S>,
}

impl<'a, S: scope::Scope> DeliveriesService<'a, S> {
    // Available on ALL scopes (ReadOnly, ReadWrite, FullAccess)
    pub async fn get(&self, tracking_number: &str) -> Result<BostaDelivery, BostaError> {
        // GET /deliveries/business/{tracking_number}
        // Header: Authorization: <raw_api_key> (NO "Bearer " prefix)
        todo!("dispatch GET with raw Authorization header")
    }
}

impl<'a, S: scope::CanWrite> DeliveriesService<'a, S> {
    // Compile-time error if invoked on BostaClient<ReadOnly>
    pub async fn create(&self, req: &CreateDeliveryRequest) -> Result<CreatedDelivery, BostaError> {
        req.validate()?;
        // POST /deliveries?apiVersion=1
        todo!("dispatch POST with pre-flight invariant checks")
    }
}

impl<'a, S: scope::CanDelete> DeliveriesService<'a, S> {
    // Compile-time error unless BostaClient<FullAccess>
    pub async fn terminate(&self, tracking_number: &str) -> Result<(), BostaError> {
        // DELETE /deliveries/business/{tracking_number}/terminate
        todo!("dispatch irreversible DELETE terminate")
    }
}

// ---------------------------------------------------------------------------
// 2. Domain-Safe Order Kind & Pre-Flight Invariants
// ---------------------------------------------------------------------------

pub const EGYPT_COUNTRY_ID: &str = "60e4482c7cb7d4bc4849c4d5";
pub const MAX_COD_EGP_PIASTRES: u64 = 3_000_000; // 30,000.00 EGP cap

#[derive(Debug, Clone, Serialize)]
pub struct CreateDeliveryRequest {
    pub kind: BostaOrderKind,
    pub business_location_id: Option<String>,
    pub business_reference: Option<String>,
    pub allow_to_open_package: bool,
    pub flex_ship: bool,
    pub delivery_images: Vec<String>,
    pub escrow_prepaid_piastres: Option<u64>,
}

#[derive(Debug, Clone, Serialize)]
pub enum BostaOrderKind {
    Deliver { drop_off_first_line: String, cod_piastres: u64 },             // type = 10
    CashCollection { pickup_first_line: String, cod_piastres: u64 },        // type = 15
    CustomerReturn { pickup_first_line: String, refund_cod_piastres: u64 }, // type = 25 (refund COD only)
    Exchange { drop_off_first_line: String, cod_piastres: u64 },            // type = 30
}

impl CreateDeliveryRequest {
    pub fn validate(&self) -> Result<(), BostaError> {
        let (first_line, cod) = match &self.kind {
            BostaOrderKind::Deliver { drop_off_first_line, cod_piastres }

| BostaOrderKind::Exchange { drop_off_first_line, cod_piastres } => {
                (drop_off_first_line.as_str(), *cod_piastres)
            }
            BostaOrderKind::CashCollection { pickup_first_line, cod_piastres } => {
                if *cod_piastres == 0 {
                    return Err(BostaError::Validation("Cash Collection requires cod > 0 (code 3006)"));
                }
                (pickup_first_line.as_str(), *cod_piastres)
            }
            BostaOrderKind::CustomerReturn { pickup_first_line, refund_cod_piastres } => {
                (pickup_first_line.as_str(), *refund_cod_piastres)
            }
        };

        // Address guide specifies > 5 chars; pickup-location guide specifies >= 5 chars
        if first_line.chars().count() <= 5 {
            return Err(BostaError::Validation("Address firstLine must exceed 5 characters"));
        }
        if cod > MAX_COD_EGP_PIASTRES {
            return Err(BostaError::Validation("COD / Refund COD exceeds 30,000 EGP cap (codes 3007/3008)"));
        }
        if let Some(prepaid) = self.escrow_prepaid_piastres {
            if prepaid > cod {
                return Err(BostaError::Validation("escrowInfo.amountToBeCollected cannot exceed total cod"));
            }
        }
        if self.flex_ship && !self.allow_to_open_package {
            return Err(BostaError::Validation("FlexShip requires allowToOpenPackage = true"));
        }
        if self.allow_to_open_package && !(1..=10).contains(&self.delivery_images.len()) {
            return Err(BostaError::Validation(
                "allowToOpenPackage requires 1..=10 ALLOW_TO_OPEN_THE_PACKAGE image URLs (code 2150)",
            ));
        }
        Ok(())
    }
}

// ---------------------------------------------------------------------------
// 3. Defensive Serde for Bosta Wire Quirks & Constant-Time Webhook Verifier
// ---------------------------------------------------------------------------

/// Handles Bosta sending `trackingNumber` as either JSON string or JSON integer.
fn deserialize_string_or_int<'de, D>(deserializer: D) -> Result<String, D::Error>
where
    D: Deserializer<'de>,
{
    #[derive(Deserialize)]
    #[serde(untagged)]
    enum StringOrInt {
        Str(String),
        Num(u64),
    }
    match StringOrInt::deserialize(deserializer)? {
        StringOrInt::Str(s) => Ok(s),
        StringOrInt::Num(n) => Ok(n.to_string()),
    }
}

#[derive(Debug, Clone, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct BostaWebhookEvent {
    #[serde(rename = "_id")]
    pub id: String,
    #[serde(deserialize_with = "deserialize_string_or_int")]
    pub tracking_number: String,
    pub state: u16,
    #[serde(rename = "type")]
    pub order_type: String,
    pub cod: Option<f64>, // Convert immediately to integer piastres upon ingestion
    pub time_stamp: i64,  // Unix milliseconds
    pub is_confirmed_delivery: Option<bool>,
    pub delivery_promise_date: Option<String>, // DD-MM-YYYY
    pub exception_reason: Option<String>,
    pub exception_code: Option<u32>,
    pub business_reference: Option<String>,
    pub number_of_attempts: Option<u32>,
}

/// Fail-closed constant-time verifier for Bosta's static webhook secret header.
/// Uses double-HMAC-SHA256 (matching some-moyasar) to mitigate timing and length leaks.
pub struct BostaWebhookVerifier {
    expected_secret: SecretString,
    allowed_ips: Option<Vec<IpAddr>>,
}

impl BostaWebhookVerifier {
    pub const OFFICIAL_BOSTA_IPS: [&'static str; 2] = ["34.89.199.241", "35.246.223.19"];

    pub fn verify_secret(&self, provided_secret: &str) -> bool {
        let expected = self.expected_secret.expose_secret();
        if expected.is_empty() |

| provided_secret.is_empty() {
            return false; // Fail-closed (SEC-01)
        }
        type HmacSha256 = Hmac<Sha256>;
        // Fixed domain separator (or per-instance random key) maps both secrets to 32-byte digests
        const KEY: &[u8] = b"some-bosta:webhook-secret-ct-eq:v1";
        let mut mac_a = HmacSha256::new_from_slice(KEY).expect("HMAC accepts any key size");
        mac_a.update(expected.as_bytes());
        let mut mac_b = HmacSha256::new_from_slice(KEY).expect("HMAC accepts any key size");
        mac_b.update(provided_secret.as_bytes());

        mac_a.finalize().into_bytes().ct_eq(&mac_b.finalize().into_bytes()).into()
    }
}

#[derive(Debug, thiserror::Error)]
pub enum BostaError {
    #[error("validation failed: {0}")]
    Validation(&'static str),
    #[error("rate limited by Bosta; retry after {retry_after:?}")]
    RateLimited { retry_after: Option<Duration> },
    #[error("Bosta API error {error_code:?} (HTTP {status}): {message}")]
    Api { status: u16, error_code: Option<u32>, message: String },
    #[error("transport error: {0}")]
    Transport(#[from] reqwest::Error),
}

// Placeholder response structs for brevity
pub struct BostaDelivery;
pub struct CreatedDelivery;
```

Two serialization discipline points are worth enforcing across every response model in `some-bosta`. First, although Bosta's wire JSON expresses `cod` in major EGP units, convert monetary fields immediately at the deserialization boundary (`(value * 100.0).round() as u64`) so all internal domain arithmetic stays strictly in integer piastres, aligning with `some-paymob` and `couriers-eg-go`. Second, avoid `#[serde(deny_unknown_fields)]` on Bosta responses and lean on `#[serde(default)]` for optional fields so upstream fields added by Bosta never break live deserialization.

## Designing the Unified `some-delivery` Multi-Carrier Crate and Bosta Adapter

The primary failure mode in multi-carrier SDK design is overfitting the shared trait layer to the first carrier integrated. If `some-delivery-core` hardcodes Bosta's district IDs, static-header webhooks, or 50-AWB email thresholds directly into its core traits, onboarding Aramex, DHL Express, FedEx, J&T Express, or Shippo/EasyPost next will trigger breaking API churn.

### Cross-Carrier Protocol Divergence Analysis

| Dimension | Bosta Core v2 *(Focal)* | Bosta Fulfillment v1 | J&T Express | Aramex | DHL Express (MyDHL) | FedEx REST | Shippo / EasyPost | `some-delivery-core` Abstraction |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Authentication** *(High Friction)* | Raw API Key (no `Bearer`); 3 scopes | Raw API Key / legacy `x-api-key` | Customer code + password | Account / PIN / Entity / Email / Password (SOAP & REST) | HTTP Basic (`Key:Secret`) + 9-digit Account | OAuth 2.0 client credentials | API Key / Token | `AuthScheme` enum + scoped key capability |
| **Addressing Model** *(High Friction)* | Mandatory EG `city` + `districtId` | Supported zones + exact SKUs | Explicit `prov`/`city`/`area` (no lookup) | Country/State/City lookup + validation | Postal code + capability validation | Postal + Address Validation API | Address verification & geocoding | `NormalizedAddress` + optional `GeoDirectoryCapability` |
| **Webhook Security** *(High Friction)* | Static custom header secret -- **NO HMAC** | Callback POST without HMAC | Webhook supported | Primarily polling (`TrackShipments`) | Push / HMAC via aggregators | Tracking webhooks + HMAC via platforms | HMAC headers (`Shippo-Auth` / `X-Hmac`) | Carrier-delegated `WebhookCapability` + `WEBHOOK_HMAC` bit |
| **Label Output** *(High Friction)* | Sync Base64 PDF `<= 50` / Async Email ZIP `> 50` | Warehouse-managed | Waybill / label | Label URL or PDF `reportId` | Base64 PDF or ZPL + Commercial Invoice | PDF/PNG/ZPL + Commercial Invoice | PDF/PNG/ZPL URLs | Polymorphic `LabelOutput` enum |
| **Idempotency** *(High Friction)* | None native -- reconcile via `businessReference` | Body `uniqueOrderReference` + `smart` partial bulk | `txlogisticId` `<= 50` chars | Shipments number range | Planned shipping ref | Reference IDs | Aggregator object IDs | `NATIVE_IDEMPOTENCY` flag + `IdempotencyBoundary` |
| **COD & Reverse** *(High Friction)* | COD `<= 30k EGP`, CRP, Exchange, Cash Collection | Fulfillment / Return / Exchange | COD (`CC_CASH`) or Prepaid (`PP_PM`/`PP_CASH`) | Domestic/MENA COD & pickup | International customs / incoterms | Domestic/Global returns + POD | Scan-based returns + customs | `DeliveryCapabilities` bitmask (`COD`, `CRP`, `EXCHANGE`, `CASH_COLLECTION`) |
| **Rate Quoting** *(Optional Trait)* | Live calculator + contract rate card | Warehouse contract | Contract rate card | Live `CalculateRate` API | Live `GET`/`POST /rates` + Landed Cost | Live `/rate/v1/rates/quotes` | Multi-carrier live rate shopping | Optional `RatingCapability` + offline `RateCardPricer` |
| **Pagination / Sync** *(Optional Trait)* | `POST` search `page`/`limit` | `GET` `page` & `limit` | Collection windows | Batch tracking arrays | Multi-piece tracking | REST pagination | Cursor / index pagination | Normalized `PageToken` enum |

Five core abstractions emerge directly from those cross-carrier contrasts and belong inside `some-delivery-core`. First, **polymorphic `LabelOutput`** accommodates Bosta's Base64 PDF (`<= 50`) and async email dispatch (`> 50`), DHL Express's Base64 PDF/ZPL documents, Aramex's hosted report URLs, and SideUp's HTML labels without forcing a brittle `Vec<u8>` return type. Second, **carrier-delegated webhook verification** lets `some-delivery`'s `WebhookDispatcher` hand raw bytes, headers, query parameters, and peer IP to each adapter's `WebhookCapability` -- running double-HMAC constant-time comparison on Bosta's static secret header while verifying `Shippo-Auth-Signature` or `X-Hmac-Signature` HMAC headers on Shippo and EasyPost, and accommodating polling-first carriers like Aramex. Third, **structured `NormalizedAddress` plus pluggable `GeoDirectoryCapability`** lets postal-code carriers (DHL, FedEx), explicit `prov`/`city`/`area` carriers (J&T Express), and strict ID-directory carriers (Bosta) share one checkout DTO via an optional `carrier_geo_ids: HashMap<CarrierId, CarrierGeoRef>` map resolved either upfront or lazily. Fourth, **fail-safe `UnifiedTrackingStatus` paired with a status-learning hook** -- a pattern proven in `couriers-eg-go` and `laravel-couriers-eg` -- maps unrecognized carrier codes to `Unknown { raw_code, raw_label }` rather than panicking or guessing, emitting a telemetry hook for rapid mapping updates. Fifth, **capability bitmasks paired with escape-hatch traits** (directly mirroring `some-payment-core`'s `PaymentCapabilities` and `some-paymob`'s `PaymobExt`) allow fail-closed routing on specialized services (`EXCHANGE`, `RETURN_PICKUP`, `CASH_COLLECTION`, `COD`) while keeping Bosta-only workflows like FlexShip and prepaid escrow accessible via `BostaExt`.

### Core Trait Contracts and Bosta Adapter Blueprint

```rust
// ===========================================================================
// Crate: some-delivery-core (HTTP-free, Rust 2024, #![forbid(unsafe_code)])
// ===========================================================================
use async_trait::async_trait;
use bitflags::bitflags;
use std::collections::BTreeMap;

bitflags! {
    #[derive(Debug, Clone, Copy, PartialEq, Eq)]
    pub struct DeliveryCapabilities: u32 {
        const BOOK_FORWARD        = 1 << 0;
        const BOOK_BULK           = 1 << 1;
        const CASH_ON_DELIVERY    = 1 << 2;
        const RETURN_PICKUP       = 1 << 3; // e.g., Bosta CRP (25)
        const EXCHANGE            = 1 << 4; // e.g., Bosta Exchange (30)
        const CASH_COLLECTION     = 1 << 5; // e.g., Bosta Cash Collection (15)
        const UPDATE_SHIPMENT     = 1 << 6;
        const CANCEL_SHIPMENT     = 1 << 7;
        const SYNC_LABEL          = 1 << 8;
        const ASYNC_BATCH_LABEL   = 1 << 9;
        const LIVE_RATING         = 1 << 10;
        const CONTRACT_RATE_CARD  = 1 << 11;
        const SCHEDULE_PICKUP     = 1 << 12;
        const GEO_DIRECTORY       = 1 << 13;
        const WEBHOOK_PUSH        = 1 << 14;
        const WEBHOOK_HMAC        = 1 << 15; // FALSE for Bosta; TRUE for EasyPost/Shippo
        const NATIVE_IDEMPOTENCY  = 1 << 16; // FALSE for Bosta Core v2; TRUE for Fulfillment v1
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct Money {
    pub amount_minor: i64, // e.g., 250_00 = 250.00 EGP
    pub currency: [u8; 3], // ISO-4217 ASCII, e.g., *b"EGP"
}

#[derive(Debug, Clone, PartialEq, Eq)]
#[non_exhaustive]
pub enum UnifiedTrackingStatus {
    Created,
    PickupScheduled,
    PickedUp,
    InTransit,
    OutForDelivery,
    OutForPickup,
    OutForExchange,
    OutForReturn,
    Delivered,
    Returned,
    Exception { action_required: bool, reason_code: Option<String> },
    ActionRequired,
    OnHold,
    Cancelled,
    Lost,
    Damaged,
    Archived,
    Unknown { raw_code: String, raw_label: Option<String> },
}

#[derive(Debug, Clone)]
pub enum LabelOutput {
    PdfBytes(Vec<u8>),
    Zpl(String),
    Html(String),
    Url(String),
    AsyncEmailDispatched { message: String },
}

/// Dyn-safe SPI trait enabling Arc<dyn DeliveryProvider> in CarrierRegistry.
#[async_trait]
pub trait DeliveryProvider: Send + Sync {
    fn carrier_id(&self) -> &'static str;
    fn capabilities(&self) -> DeliveryCapabilities;

    async fn book_shipment(&self, req: &UnifiedShipmentRequest) -> Result<BookedShipment, DeliveryError>;
    async fn track(&self, tracking_number: &str) -> Result<TrackingSnapshot, DeliveryError>;
    async fn get_labels(&self, req: &LabelRequest) -> Result<LabelOutput, DeliveryError>;
    async fn cancel(&self, tracking_number: &str) -> Result<(), DeliveryError>;

    // Optional capability accessors (fail-closed if None)
    fn webhooks(&self) -> Option<&dyn WebhookCapability> { None }
    fn pickups(&self) -> Option<&dyn PickupCapability> { None }
    fn rating(&self) -> Option<&dyn RatingCapability> { None }
    fn geo(&self) -> Option<&dyn GeoDirectoryCapability> { None }
}

/// Escape hatch implemented on BostaAdapter for Bosta-specific capabilities
/// (mirrors PaymobExt in some-paymob).
#[async_trait]
pub trait BostaExt: Send + Sync {
    async fn book_with_flex_ship_and_escrow(
        &self,
        req: &UnifiedShipmentRequest,
        escrow_prepaid: Money,
        product_image_urls: &[String],
    ) -> Result<BookedShipment, DeliveryError>;
}

// ===========================================================================
// Adapter Mapping: Disambiguating Bosta (order_type, state_code) -> Unified
// ===========================================================================

pub fn normalize_bosta_state(
    state_code: u16,
    order_type: &str,
    exception_code: Option<u32>,
) -> UnifiedTrackingStatus {
    let is_reverse = matches!(order_type, "CRP" | "CUSTOMER_RETURN_PICKUP" | "RTO" | "EXCHANGE");
    match state_code {
        10 | 11 => UnifiedTrackingStatus::Created,
        20 => UnifiedTrackingStatus::PickupScheduled,
        21 | 23 => UnifiedTrackingStatus::PickedUp,
        22 => {
            if order_type == "EXCHANGE" {
                UnifiedTrackingStatus::OutForExchange
            } else {
                UnifiedTrackingStatus::OutForPickup
            }
        }
        24 | 25 | 30 => UnifiedTrackingStatus::InTransit,
        40 => UnifiedTrackingStatus::OutForDelivery,
        41 => {
            if is_reverse {
                UnifiedTrackingStatus::OutForReturn
            } else {
                UnifiedTrackingStatus::OutForDelivery
            }
        }
        45 => UnifiedTrackingStatus::Delivered,
        46 | 60 => UnifiedTrackingStatus::Returned,
        47 => {
            // Forward codes 5, 13, 14 and Return code 22 require merchant data modification
            let action_required = matches!(exception_code, Some(5 | 13 | 14 | 22));
            UnifiedTrackingStatus::Exception {
                action_required,
                reason_code: exception_code.map(|c| c.to_string()),
            }
        }
        48 | 49 => UnifiedTrackingStatus::Cancelled,
        100 => UnifiedTrackingStatus::Lost,
        101 => UnifiedTrackingStatus::Damaged,
        102 => UnifiedTrackingStatus::Exception {
            action_required: false,
            reason_code: Some("INVESTIGATION".into()),
        },
        103 => UnifiedTrackingStatus::ActionRequired,
        104 => UnifiedTrackingStatus::Archived,
        105 => UnifiedTrackingStatus::OnHold,
        other => UnifiedTrackingStatus::Unknown {
            raw_code: other.to_string(),
            raw_label: None,
        },
    }
}

// Placeholder core types for conciseness
pub struct UnifiedShipmentRequest { pub metadata: BTreeMap<String, String> }
pub struct BookedShipment;
pub struct TrackingSnapshot;
pub struct LabelRequest;
pub enum DeliveryError { Transient, Permanent }
pub trait WebhookCapability: Send + Sync {}
pub trait PickupCapability: Send + Sync {}
pub trait RatingCapability: Send + Sync {}
pub trait GeoDirectoryCapability: Send + Sync {}
```

Crucially, `BostaAdapter::capabilities()` reflects the configured key scope dynamically at runtime: constructed with a `ReadWrite` key, `CANCEL_SHIPMENT` stays unset so `some-delivery` fails closed locally before making a doomed `DELETE` call, whereas a `FullAccess` key enables `CANCEL_SHIPMENT`. Likewise, `BostaAdapter` sets `WEBHOOK_PUSH` while leaving `WEBHOOK_HMAC` unset (signaling static-header verification) and leaves `NATIVE_IDEMPOTENCY` unset (automatically engaging `IdempotencyBoundary` and `businessReference` reconciliation).

### Multi-Carrier Orchestration, Routing, and Cooldown Patterns

Modeled directly on `some-payment`'s `PaymentOrchestrator`, `CountryRoutingPolicy`, `FallbackChain`, `IdempotencyBoundary`, and `WebhookDispatcher` -- while incorporating logistics routing mechanics proven in third-party Egyptian multi-carrier libraries (`couriers-eg-go` and `laravel-couriers-eg`) -- the `some-delivery` facade crate coordinates five composable subsystems:

- **Multi-stage routing and rate shopping:** First, `CountryRoutingPolicy` and `DeliveryCapabilities` restrict candidates to carriers serving the origin/destination corridor and supporting the requested workflow (e.g., routing domestic Egypt `EG` COD, Exchange, or CRP shipments to Bosta or J&T Express while routing cross-border shipments to DHL Express or FedEx). Second, `ZoneCoverageFilter` checks cached district availability (`dropOffAvailability` / `pickupAvailability`) on carriers implementing `GeoDirectoryCapability` so out-of-coverage districts fail over cleanly prior to dispatch instead of triggering Bosta `3003` or NDR `12` failures. Third, `RateShoppingPolicy` scores remaining carriers via `Cheapest`, `Priority`, `Fastest`, or a custom `ScoreFunc`, comparing live API quotes alongside zero-latency offline `RateCardPricer` tables.
- **Transient cooldown circuit breaking:** Whenever an adapter reports HTTP `429` (including Bosta's `retryAfter` backoff windows) or `5xx`/timeout outages, `CarrierCooldown` temporarily deprioritizes that carrier inside `FallbackChain`, falling back to trying cooled-down carriers only if no healthy candidate remains.
- **Idempotent booking with timeout reconciliation:** Whenever `NATIVE_IDEMPOTENCY` is unset (as on Bosta Core API v2), `IdempotencyBoundary` acquires an `InFlight(idempotency_key)` lease in `IdempotencyStore`, writes the key into Bosta's `businessReference`, and -- if a network timeout leaves the outcome ambiguous -- queries `POST /deliveries/search` by `businessReference` to recover any already-created tracking number before allowing a retry.
- **Unified webhook dispatch and deduplication:** `WebhookDispatcher` receives raw request bytes, headers, query strings, and peer IP across Axum, Actix-Web, Rocket, and Tonic, invokes the matching carrier's `WebhookCapability` (running double-HMAC constant-time verification plus optional IP allowlisting for Bosta, or HMAC-SHA256 verification for Shippo/EasyPost/FedEx), normalizes the payload into `UnifiedTrackingEvent`, and deduplicates carrier retries through `DedupStore` keyed by `(carrier_id, tracking_number, raw_state_code, timestamp_ms)`.
- **Observability and PII-scrubbed lifecycle hooks (`HookChain`):** Exposes `before_request`, `after_response`, `on_unknown_status`, and `on_carrier_failover` callbacks while automatically redacting API keys, webhook secrets, customer phone numbers, emails, and street addresses.

## Quality Gates, Verification Harness, and Phased Implementation Roadmap

Matching the engineering rigor of `some-stripe`, `some-moyasar`, `some-paymob`, and `some-payment` means wiring automated quality gates into CI from the first commit:

- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets --all-features -- -D warnings`
- `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps`
- Feature power-set checks (`--no-default-features`, `--features bosta`, `--features fulfillment`, `--all-features`)
- Canary secret-redaction suite inside `some-delivery-testing` embedding distinct canary tokens into `api_key`, `webhook_secret`, `receiver.phone`, and `receiver.email`, asserting zero leaks across every `Debug`/`Display` error formatter

For offline contract verification, ship a `wiremock`-backed `BostaMockServer` under `some-bosta`'s `test-utils` feature populated with golden fixtures covering every known wire edge case: integer and string `trackingNumber` webhooks, `DD-MM-YYYY` dates, all 23 state codes across forward and return types, all 24 distinct NDR exception codes, bimodal `<= 50` Base64 PDF vs `> 50` email AWB responses, HTTP `400` with `errorCode: 429` and `retryAfter`, and HTTP `400` with `errorCode: 1066`. Then execute `some-delivery-testing`'s shared `CarrierConformanceSuite` against `BostaAdapter`.

### Pre-`v0.1.0` Live Staging Verification Checklist (`https://stg-app.bosta.co/api/v2`)

1. Confirm exact accepted field names and casing for `specs.packageType` versus `specs.size` on `POST /deliveries?apiVersion=1`, plus the exact JSON field used for CRP refund COD values (`errorCode: 3005`).
2. Verify the exact live v2 `DELETE` termination route (`/deliveries/business/{trackingNumber}/terminate` vs `/deliveries/business/{id}/terminate` vs `/deliveries/{id}`) and pickup-location CRUD routes (`/pickup-locations/{id}` vs `PUT /businesses/{businessId}`).
3. Confirm the accepted `scheduledTimeSlot` format (`"10:00 to 13:00"` vs `"10:00-13:00"`) and `repeatedData.days` values on `POST /pickups`.
4. Capture live JSON response payloads from `GET /pricing/shipment/calculator`, the insurance fee estimator endpoint, `POST /deliveries/bulk?apiVersion=1` (both success and `errorCode: 1061` partial failure), and the store products listing endpoint.
5. Test whether `Read Only` keys are accepted or rejected on `POST /deliveries/search` and `POST /deliveries/mass-awb`, and confirm non-Egypt `countryId` identifiers if Saudi Arabia support is on the roadmap.

### Phased Build Sequence

| Phase | Target Crate(s) | Scope & Concrete Deliverables | Exit Criteria |
| :---: | :--- | :--- | :--- |
| **Phase 1** | `some-bosta` (`v0.1.0`) | `core` (HTTPS transport, raw `Authorization`, `ApiKeyScope` typestates, `BostaError`, `Retry-After` backoff), `geo` (cities/zones/districts + weekly cache), `deliveries` (create, bulk create, get, track, search, update, terminate, bimodal `mass-awb`). | All Staging checklist fixtures verified; `BostaMockServer` wire tests and canary redaction pass. |
| **Phase 2** | `some-bosta` (`v0.2.0`) | `webhooks` (double-HMAC constant-time verifier, IP allowlist, `StringOrInt` `trackingNumber`, 23-state and 24-code NDR models), `pickups` and `pickup-locations` (`available-dates`, `creationValidity`, recurring), `pricing` (live calculator + insurance). | Axum and Actix-Web webhook reference servers verified in `examples/`. |
| **Phase 3** | `some-delivery-core` (`v0.1.0`) | HTTP-free primitives (`Money`, `NormalizedAddress`, `UnifiedTrackingStatus`, `LabelOutput`, `DeliveryError`), `DeliveryCapabilities` bitmask, `#[async_trait] DeliveryProvider` + granular capability traits + `IdempotencyStore` and `DedupStore` contracts. | Zero HTTP/TLS transitive dependencies; full doc-tests green. |
| **Phase 4** | `some-delivery` + `some-bosta` (`some-delivery-adapter`) | `BostaAdapter` + `BostaExt`, `CarrierRegistry`, `DeliveryOrchestrator`, `CountryRoutingPolicy`, `ZoneCoverageFilter`, `RateShoppingPolicy`, `CarrierCooldown`, `IdempotencyBoundary` (with `businessReference` recovery), `WebhookDispatcher`. | End-to-end offline orchestrator example and `some-delivery-testing` `CarrierConformanceSuite` passing on `BostaAdapter`. |
| **Phase 5** | `some-bosta` (`v0.3.0`) | Optional `fulfillment` module (`api-fulfillment.bosta.co/api/v1` with `uniqueOrderReference` and `smart` bulk mode), `analytics`, `products`, `onboarding`, and `async-stream` auto-pagination. | Feature-matrix CI green across all flag combinations. |
| **Phase 6** | Second Carrier (e.g., `some-dhl` or `some-aramex`) | Integrate a structurally distinct carrier (e.g., DHL Express MyDHL Basic Auth + postal codes + ZPL/commercial invoices, or Aramex MENA) behind `some-delivery`. | Demonstrates `some-delivery-core` traits hold across heterogeneous logistics protocols with zero breaking changes to `BostaAdapter`. |

Completing Phases 1 and 2 first gives Egyptian Rust commerce backends an immediately usable, idiomatic Bosta SDK grounded in live Staging contracts; executing Phase 6 against a non-Bosta carrier then stress-tests `some-delivery-core` across genuine protocol diversity before locking a stable `v1.0` contract alongside `some-payment`.

## References & Data Sources

- **Some(CS) Ecosystem:** [someofcs.tech](https://someofcs.tech/), [some-payment](https://github.com/some-of-cs/some-payment), [some-stripe](https://github.com/some-of-cs/some-stripe), [some-moyasar](https://github.com/some-of-cs/some-moyasar), [some-paymob](https://github.com/some-of-cs/some-paymob)
- **Bosta Official Documentation:** [Create Your First Delivery](https://docs.bosta.co/docs/how-to/create-your-first-delivery/), [Get Your API Key](https://docs.bosta.co/docs/how-to/get-your-api-key/), [Format Bosta Address](https://docs.bosta.co/docs/how-to/format-bosta-address/), [Print Air Waybills](https://docs.bosta.co/docs/how-to/print-awbs/), [Get Delivery Status via Webhook](https://docs.bosta.co/docs/how-to/get-delivery-status-via-webhook/), [Create Your First Pickup Location](https://docs.bosta.co/docs/how-to/create-your-first-pickup-location/), [Create Your First Pickup](https://docs.bosta.co/docs/how-to/create-your-first-pickup/), [Create Your Account](https://docs.bosta.co/docs/how-to/create-your-account/), [Get Your Authorization Token](https://docs.bosta.co/docs/how-to/get-your-authorization-token/), [IP Whitelisting](https://docs.bosta.co/docs/how-to/whitelisting/), [Bosta Egypt Pricing](https://bosta.co/en-eg/pricing), [Bosta GitHub Org](https://github.com/bostaapp)
- **Bosta Fulfillment API v1:** [API Overview](https://docs-fulfillment.bosta.co/api-reference/Api/), [Create Bulk Orders](https://docs-fulfillment.bosta.co/api-reference/createorder/create-bulk-orders/)
- **Community Bosta Drivers & Multi-Carrier References:** [shipbridge-bosta](https://github.com/mohamedhekal/shipbridge-bosta/blob/main/docs/API.md), [Bosta.Net](https://github.com/SENESO/Bosta.Net), [Analify Core API Overview](https://analify-ai.readme.io/docs/core-api-overview), [AnythingMCP Bosta Guide](https://anythingmcp.com/guides/connect-bosta-to-cursor), [couriers-eg-go](https://pkg.go.dev/github.com/deva7mad/couriers-eg-go), [laravel-couriers-eg](https://github.com/deva7mad/laravel-couriers-eg), [MyDHL API Guide](https://www.carrierintegrations.com/how-to-create-a-dhl-express-label-with-mydhl-api/), [Webhook Signature Schemes Across 10 Shipping APIs](https://carrierintegrationsoftware.com/webhook-signature-schemes-across-10-shipping-apis/)