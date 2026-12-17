# Oppulence Engineering Documenso Fork — Feature & Architecture Wiki

Welcome to the engineering wiki for [`Oppulence-Engineering/documenso`](https://github.com/Oppulence-Engineering/documenso) — our **100% AGPL-3.0**, self-hosted document signing microservice (forked from Hill's AGPL-only fork [`hillmarkets/documenso`](https://github.com/hillmarkets/documenso) of [`documenso/documenso`](https://github.com/documenso/documenso)).

This wiki catalogs every feature from **RFC 086** that belongs **inside this AGPL-3.0 repository**: all **30 core fork features (`F001`–`F030`)** plus **2 generic extension API hooks** (`F064` field-coordinate batch placement and `F092`/`F093` pre-seal field validation webhook).

> **Strict Scope Rule:** Proprietary business logic (AR collections, payment plans, cash-flow forecasting, accounting practice workflows, AP vendor payouts) **never** lives in this repository. Downstream applications integrate with this service strictly over versioned HTTPS REST (`/api/v2/*`), HMAC-SHA256 webhooks, and sandboxed `<iframe>` signing/authoring sessions.

## Baseline Already Shipped in This Fork

| Capability | Status | Code Location |
| --- | --- | --- |
| Pure **AGPL-3.0** (`packages/ee/` purged) | **Done** | Root `LICENSE`, `packages/` |
| **`INSTANCE` / `ORGANISATION` / `TEAM`** API tokens & headers (`x-organisation-id`, `x-team-id`) | **Done** | `/api/v2/organisation/*`, `/api/v2/team/*`, `/api/v2/admin/*`, `/api/v2/openapi.json` |
| Instance-wide & org-wide **Webhooks** | **Done** | Admin & Org Webhook settings |
| **Google Cloud KMS / HSM** PDF signing transport | **Done** | `packages/signing/transports/google-cloud.ts` |
| **RFC 3161 TSA** timestamp authority hook | **Done** | `NEXT_PRIVATE_SIGNING_TIMESTAMP_AUTHORITY` |
| **Gotenberg** PDF rendering + **Lingui** i18n + **American English** | **Done** | `docker/`, `lingui.config.ts`, `scripts/americanize-en-catalog.mjs` |

## Wiki Navigation

1. **[Architecture & AGPL-3.0 Boundary](Architecture-and-AGPL-Boundary)** — Copyleft containment, multi-tenant isolation, cryptographic signing sequence, and upstream sync rules.
2. **[Track 1: Core Engine, Cryptography & AATL Trust (`F001`–`F010`)](Track-1-Core-Engine-Cryptography-and-AATL)** — CI license guard, GCP Cloud HSM AATL, PAdES-B-LT LTV, cert rotation watchdog, namespace isolation, R2 + 7-yr S3 Object Lock WORM, SESv2 DKIM routing, Gotenberg/Typst PDFs, HMAC webhook DLQ, AGPL footer.
3. **[Track 2: Authoring Studio, Smart Fields & Signer UX (`F011`–`F020`)](Track-2-Authoring-Smart-Fields-and-UX)** — Clean-room AGPL iframe authoring, financial field primitives, formula totals, conditional branching, interactive pricing tables, mobile one-thumb UX, 6-language i18n, WCAG 2.1 AA a11y, signer attachments, inline redline comments.
4. **[Track 3: Identity, Security & Enterprise Compliance (`F021`–`F030`)](Track-3-Identity-Security-and-Compliance)** — OIDC/MFA/Passkey step-up signing, external IDV gate, SMS/Email OTP, Argon2id access codes, public `/verify` SHA-256 checker, court-ready completion certificates, per-tenant KMS CMEK, IP/geo-fencing, legal-hold vs. GDPR crypto-shredding, SOC 2 SIEM stream.
5. **[Extension Hooks, Delivery Plan & Failure Drills](Extension-Hooks-and-Delivery-Plan)** — Generic batch field-coordinate API, synchronous pre-seal field validation webhook, Wave 0–4 fork roadmap, and mandatory adversarial drills.
