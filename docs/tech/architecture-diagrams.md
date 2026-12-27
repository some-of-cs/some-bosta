# System Flow & Architecture Diagrams (`some-bosta`)

## 1. Crate Microkernel & Feature Topology

```mermaid
flowchart TB
    APP["Application / Reference Servers<br/>(Axum 0.8 · Actix-Web >=4.18.2 · Rocket 0.5 · Tonic 0.12)"]

    subgraph CRATE["some-bosta (Rust 2024 · MSRV 1.85 · #![forbid(unsafe_code)])"]
        CLIENT["BostaClient&lt;ReadOnly | ReadWrite | FullAccess&gt;<br/>Arc&lt;BostaCore&gt; · HTTPS-Only · Raw Authorization · Retry-After"]
        DEL["deliveries<br/>Typed OrderKind · Pre-Flight Guards · Bimodal AWB"]
        GEO["geo<br/>Cities/Zones/Districts · 7d TTL Cache"]
        PICK["pickups<br/>Validity · Available Dates · Recurring"]
        PRICE["pricing<br/>Live Calculator · Insurance · 12h Cache"]
        HOOK["webhooks<br/>Double-HMAC CT-Eq · IP Allowlist · 23 States · 24 NDR"]
        OPT["Opt-In Features<br/>fulfillment (v1) · analytics · onboarding · async-stream · test-utils"]
    end

    BOSTA_V2["Bosta Core Shipping API v2<br/>https://app.bosta.co/api/v2"]
    BOSTA_FUL["Bosta Fulfillment API v1<br/>https://api-fulfillment.bosta.co/api/v1"]

    APP --> CLIENT
    CLIENT --> DEL & GEO & PICK & PRICE & HOOK & OPT
    DEL & GEO & PICK & PRICE --> BOSTA_V2
    OPT -->|"feature = 'fulfillment'"| BOSTA_FUL
    BOSTA_V2 -.->|"Static-Secret Push Webhook"| HOOK
```

## 2. Fail-Closed Webhook Ingestion & Polymorphic State Normalization

```mermaid
sequenceDiagram
    participant B as Bosta Webhook Sender
    participant S as Axum / Actix / Rocket / Tonic
    participant V as BostaWebhookVerifier
    participant D as InMemoryDeduplicator
    participant N as State & NDR Normalizer

    B->>S: POST /webhooks/bosta (Custom Header + JSON)
    S->>V: verify_ip(peer_ip) [optional]
    alt IP not in [34.89.199.241, 35.246.223.19]
        V-->>S: Reject (403 Forbidden)
    end
    S->>V: verify_secret(provided) via Double-HMAC-SHA256 + subtle::ct_eq
    alt Empty or mismatched secret (Fail-Closed SEC-01)
        V-->>S: Reject (401 Unauthorized)
    end
    S->>N: Deserialize BostaWebhookEvent (StringOrInt trackingNumber, DD-MM-YYYY)
    S->>D: Check (trackingNumber, state, timeStamp)
    alt Duplicate delivery
        D-->>S: 200 OK (Idempotent No-Op)
    else Fresh event
        S->>N: normalize(state_code, order_type, exception_code)
        Note over N: Disambiguate 22 (CRP vs EXCHANGE) & 41 (SEND vs Return)<br/>Flag merchant-actionable NDR codes (5, 13, 14, 22)
        N-->>S: NormalizedEvent -> Application Handler (200 OK)
    end
```
