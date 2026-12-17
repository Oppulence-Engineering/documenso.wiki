# Extension Hooks, Delivery Plan & Failure Drills

## 1. Generic Fork Extension Hooks (Powering Downstream AI & Verification Features)

These two generic, domain-agnostic API hooks live inside `Oppulence-Engineering/documenso` so downstream apps can plug in AI field placement and live field validation without leaking any proprietary business logic into the AGPL repo:

| Hook | Downstream RFC 086 Consumers | API Contract |
| --- | --- | --- |
| **Batch Smart-Field Coordinate Placement** | `F064` (AI Smart Field Auto-Placement via OCR/Vision) | `POST /api/v2/documents/:id/fields/batch` accepting `{ fields: [{ recipientId, page, x, y, width, height, type, meta }] }` in normalized `[0..1]` page coordinates with full schema validation and idempotency key. |
| **Synchronous Pre-Seal Field Validation Webhook** | `F092` (Live W-9 TIN/OFAC validation), `F093` (Bank-change routing/account validation) | Per-template optional HTTPS callback (`field.validate`, strict 5s timeout, HMAC-SHA256 signed) invoked before sealing; returns `{ valid: true }` or `{ valid: false, fieldErrors: [{ fieldKey, message }] }` rendered inline to the signer. |

## 2. Fork Delivery Waves

```mermaid
flowchart LR
    W0["Wave 0 (Wks 1-2)
F001 CI Guard + F002 AATL Cert
F003 LTV + F004 Watchdog
F006 S3 WORM + F009 Webhook DLQ
F010 AGPL Footer"]
    W1["Wave 1 (Wks 3-5)
F007 SESv2 Routing + F008 Gotenberg Hardening
F016 Mobile UX + F026 Court Cert
Batch Field API Hook"]
    W2["Wave 2 (Wks 6-10)
F011 Clean-Room Embed Authoring
F012-F015 Financial Fields, Formulas,
Branching & Interactive Pricing Tables
F019 Attachments + F020 Redline Comments"]
    W3["Wave 3 (Mos 3-5)
F017 6-Lang i18n + F018 WCAG 2.1 AA
F021-F025 MFA/IDV/OTP/PIN & /verify
F027-F030 CMEK, Geo, Legal Hold, SIEM
Pre-Seal Validation Webhook Hook"]

    W0 --> W1 --> W2 --> W3
```

## 3. Mandatory Fork Verification & Adversarial Failure Drills

1. **AGPL Contamination Guard (`F001`):** CI fails if any PR re-introduces `packages/ee/`, `@documenso/ee`, or `Documenso Commercial License` text.
2. **AATL & PAdES-B-LT Verification (`F002`/`F003`):** Every sealed PDF validates cleanly in Adobe Acrobat (`Signature is valid` + `LTV enabled`) and `pdfsig`; mutating 1 byte fails `/verify` (`F025`) immediately.
3. **Cross-Organisation Isolation (`F005`):** Adversarial API tests using `ORGANISATION` and `TEAM` tokens confirm cross-organisation reads, downloads, and voids return `404`.
4. **Webhook Integrity & Replay (`F009`):** Tampered payloads or timestamps >5 minutes fail verification; DLQ replay preserves original `X-Documenso-Event-Id` for downstream idempotency.
5. **Formula & Field Tamper Resistance (`F012`/`F013`):** Submitting modified client-side totals or malformed EIN/ABA/currency payloads is rejected server-side before sealing.
6. **Legal Hold Override (`F029`):** Attempting GDPR erasure on a `legal_hold = true` envelope fails closed with an audited `409 Conflict`.
