# Architecture & AGPL-3.0 Boundary

## 1. AGPL-3.0 Legal Containment Rules

1. **Zero Commercial License Code:** Upstream `documenso/documenso` gates 9 enterprise features under `packages/ee/` (`The Documenso Commercial License`). Our fork is based on Hill's AGPL-only fork with `packages/ee/` completely deleted. Never re-introduce `packages/ee/` during upstream merges.
2. **Public Source & Attribution:** Keep this repository public under **AGPL-3.0**, preserve Documenso, Inc. and Hill Technologies Inc. copyright notices, and expose a link to the deployed commit SHA in the signing app footer (`F010`).
3. **Wire-Only Integration Contract:** All downstream applications communicate strictly over HTTPS REST (`/api/v2/*`), signed webhooks, and browser `<iframe>` embeds. No server code from this repo is imported into proprietary repositories.

## 2. Service & Containment Architecture

```mermaid
flowchart LR
    subgraph Clients["Downstream SaaS Clients (Wire-Only Boundary)"]
        C1["Tenant Product A
(x-organisation-id header)"]
        C2["Tenant Product B
(x-organisation-id header)"]
        C3["Tenant Product C
(x-organisation-id header)"]
    end

    subgraph Fork["Oppulence-Engineering/documenso (Public AGPL-3.0 Microservice)"]
        API["Hono + React Router + tRPC / OpenAPI v2
INSTANCE / ORGANISATION / TEAM Scopes"]
        UI["Clean-Room AGPL Authoring & Signing UI
(packages/ee/ permanently removed)"]
        PDF["Gotenberg + Typst PDF Pipeline
+ Financial Fields & Formula Engine"]
        SIGN["packages/signing/transports/google-cloud.ts
+ PAdES-B-LT LTV + Audit Certificate"]
        DB[("Isolated PostgreSQL
(Prisma)")]
        API --> DB
        UI --> DB
        API --> PDF --> SIGN
    end

    subgraph Infra["Trust, Storage & Delivery"]
        HSM["Google Cloud KMS HSM
+ DigiCert/GlobalSign AATL Cert"]
        TSA["RFC 3161 TSA
+ OCSP / CRL"]
        WORM["Cloudflare R2 (Hot)
+ AWS S3 Object Lock (7-yr WORM)"]
        MAIL["AWS SESv2 (Per-Org DKIM)
+ SMS OTP Provider"]
    end

    C1 <-->|"HTTPS REST + HMAC Webhooks + iframe"| API
    C2 <-->|"HTTPS REST + HMAC Webhooks + iframe"| API
    C3 <-->|"HTTPS REST + HMAC Webhooks + iframe"| API
    SIGN --> HSM
    SIGN --> TSA
    SIGN --> WORM
    API --> MAIL
```

## 3. Cryptographic AATL + PAdES-B-LT Signing Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Signer as External Signer / Approver
    participant Embed as Parent App (iframe)
    participant Fork as Oppulence-Engineering/documenso
    participant StepUp as Step-Up Gate (OIDC MFA / External IDV / OTP)
    participant HSM as Google Cloud KMS HSM + AATL Cert
    participant TSA as RFC 3161 TSA + OCSP/CRL
    participant Store as R2 (Hot) + AWS S3 Object Lock (7-yr WORM)
    participant Hook as Downstream Webhook Receiver

    Embed->>Fork: Mint short-lived iframe signing token (origin-locked)
    Fork-->>Embed: Render PDF + live-validated financial fields
    Signer->>Fork: Open document & satisfy configured step-up gate
    Fork->>StepUp: Verify MFA / IDV / OTP assertion
    StepUp-->>Fork: Verified proof hash
    Signer->>Fork: Fill fields + accept ESIGN consent + click Sign
    Fork->>Fork: Recompute formulas server-side + call optional pre-seal validation hook + append Audit Certificate
    Fork->>HSM: Sign PDF ByteRange SHA-256 digest inside HSM
    HSM-->>Fork: AATL-backed PKCS#7 / CMS signature
    Fork->>TSA: Fetch RFC 3161 timestamp + OCSP/CRL proofs
    TSA-->>Fork: Embed PAdES-B-LT DSS + LTV timestamp
    Fork->>Store: Write sealed PDF + audit cert to R2 & S3 Object Lock
    Fork->>Hook: POST signed webhook (HMAC-SHA256 + timestamp + X-Documenso-Event-Id)
    Hook-->>Fork: 200 OK
```

## 4. Upstream Sync Workflow

Track both `upstream` (`documenso/documenso`) and `hill` (`hillmarkets/documenso`):

```sh
git remote add upstream https://github.com/documenso/documenso.git
git remote add hill https://github.com/hillmarkets/documenso.git
git fetch upstream hill
```
