# Awesome US Cash-Pay & Out-of-Network Private Practice Tools (2026)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Updated](https://img.shields.io/badge/updated-2026-brightgreen.svg)](#)

A curated 2026 guide and comparison of superbill generators, No Surprises Act Good Faith Estimate (GFE) tools, lightweight EHR alternatives, and billing checklists for independent US cash-pay and out-of-network clinicians — including mental health therapists, physical therapists (PT), speech-language pathologists (SLP), medical massage therapists (LMT), acupuncturists (LAc), and chiropractors (DC).

> **Privacy First**: Many solo cash-pay clinicians leave \$50–\$99/month cloud EHRs because they only need clean monthly superbills and Good Faith Estimates without uploading sensitive patient PHI to external servers. This guide compares **100% browser-local (zero-upload)** tools against traditional cloud EHRs.

---

## Contents

- [2026 Comparison: Superbill & Good Faith Estimate Tools vs. Cloud EHRs](#2026-comparison-superbill--good-faith-estimate-tools-vs-cloud-ehrs)
- [Local-First (Zero Cloud PHI) Superbill & GFE Generators](#local-first-zero-cloud-phi-superbill--gfe-generators)
- [Affordable Cloud EHRs for Private-Pay Practices](#affordable-cloud-ehrs-for-private-pay-practices)
- [2026 Superbill 8-Field Insurer Rejection Checklist](#2026-superbill-8-field-insurer-rejection-checklist)
- [No Surprises Act Good Faith Estimate (GFE) Checklist](#no-surprises-act-good-faith-estimate-gfe-checklist)
- [Quick Reference: Common CPT & Modifier Codes by Self-Pay Specialty](#quick-reference-common-cpt--modifier-codes-by-self-pay-specialty)

---

## 2026 Comparison: Superbill & Good Faith Estimate Tools vs. Cloud EHRs

| Tool | Architecture & PHI Privacy | Account Required | Specialties / Templates | Pricing (2026) | Free Tier |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[SuperbillPDF](https://superbillpdf.com)** | **100% Browser-Local** (`connect-src 'self'`, zero cloud PHI upload, local IndexedDB vault) | **No** | 6 self-pay specialties (Therapy, PT, SLP, Massage, Acupuncture, Chiro) + Good Faith Estimate | **One-time** Launch Offer: \$9 (30-Day) / \$19 (Lifetime Solo) / \$29 (Lifetime Practice); zero subscriptions | Up to 2 service lines/PDF, no sign-up |
| **SimplePractice** | Full Cloud EHR (BAA included) | Yes | Mental health, PT, OT, SLP | \$49–\$99+/month | 30-day trial |
| **Sessions Health** | Lightweight Cloud EHR (BAA included) | Yes | Mental health therapists | ~\$39+/month | Free up to 3 clients |
| **TherapyNotes** | Full Cloud EHR (BAA included) | Yes | Behavioral health | ~\$59+/month | 30-day trial |
| **Jane App** | Cloud Practice Management (BAA) | Yes | PT, Chiro, Massage, Acu, Mental Health | \$54–\$99+/month | Demo |
| **Superbilled.com** | Cloud Superbill Web App | Yes | General superbills & GFE | \$15/mo (Pro) / \$29/mo (Practice) | 5 lifetime superbills + 5 GFEs/mo |
| **Word / Canva / Excel** | Local file (manual math) | Optional | Generic DIY | Free / Paid suite | Free (prone to math & formatting errors) |

---

## Local-First (Zero Cloud PHI) Superbill & GFE Generators

- **[SuperbillPDF](https://superbillpdf.com)** — 100% client-side, zero-upload superbill and [Good Faith Estimate Template](https://superbillpdf.com/good-faith-estimate) PDF generator built for US cash-pay clinicians. Enforces strict `connect-src 'self'` CSP so patient names, DOBs, diagnosis codes, and generated vector PDFs never leave your device. Includes 1-click Weekly Repeat for monthly multi-session superbills, exact integer-cent math, custom clinic logo & drawn e-signature, local IndexedDB client/provider vault with JSON backup, and CSV tax ledger export.
  - Specialty-specific presets:
    - [Mental Health Therapy Superbill Template](https://superbillpdf.com/therapy-superbill-template) (`90791`, `90834`, `90837`, POS `10`/`11`, `-95` telehealth)
    - [Physical Therapy (PT) Superbill Template](https://superbillpdf.com/physical-therapy-superbill-template) (`97161–97164`, `97110`, `97140`, `GP` modifier)
    - [Speech Therapy (SLP) Superbill Template](https://superbillpdf.com/speech-therapy-superbill-template) (`92521–92524`, `92507`, `GN` modifier)
    - [Medical Massage (LMT) Superbill Template](https://superbillpdf.com/massage-therapy-superbill-template) (`97124`, `97140`, Referring Physician Name & NPI)
    - [Acupuncture (LAc) Superbill Template](https://superbillpdf.com/acupuncture-superbill-template) (`97810`/`97811`, `97813`/`97814` 15-min units)
    - [Chiropractic (DC) Superbill Template](https://superbillpdf.com/chiropractic-superbill-template) (`98940–98943` spinal & extraspinal CMT)
    - [Good Faith Estimate (No Surprises Act) Template](https://superbillpdf.com/good-faith-estimate)

---

## Affordable Cloud EHRs for Private-Pay Practices

*Best if you also need integrated cloud clinical notes, client portals, automated credit card processing, and telehealth video in one subscription:*

- **[Sessions Health](https://www.sessionshealth.com/)** — Popular budget-friendly alternative to SimplePractice for solo mental health therapists.
- **[TherapyNotes](https://www.therapynotes.com/)** — Strong structured clinical documentation and billing backend.
- **[Jane App](https://jane.app/)** — Widely used by cash-pay physical therapists, chiropractors, acupuncturists, and massage clinics.
- **[Carepatron](https://www.carepatron.com/)** — Freemium workspace with general healthcare templates and EHR modules.

---

## 2026 Superbill 8-Field Insurer Rejection Checklist

Out-of-network insurers most commonly reject client-submitted superbills when any of these 8 fields is missing or inconsistent:

1. **Provider Identifiers**: Rendering NPI (Type 1), Billing/Group NPI (Type 2 if applicable), Tax ID / EIN, License Number/Credentials, and physical practice street address (avoid PO-box-only headers).
2. **Patient Demographics**: Full legal name matching the insurance card and exact Date of Birth (DOB).
3. **Itemized Date of Service (DOS)**: Each visit on its own line item — never lump multiple weekly sessions into a single date range.
4. **Place of Service (POS) Code**: `11` (in-office), `10` (telehealth provided in the patient's home), or `02` (telehealth outside the patient's home).
5. **CPT Code + Modifier + Units**: Exact procedural code paired with required modifiers (`-95` for telehealth, `GP` for PT, `GN` for SLP) and unit counts.
6. **Billable ICD-10 Diagnosis Code**: Specific billable code (e.g., `F41.1`, `M54.50`) — not a truncated category header.
7. **Paid-in-Full Financial Math**: Fee charged per line, total charged, total paid by client, and **$0.00 balance due ("Paid in Full")** so reimbursement goes directly to the patient.
8. **Provider Signature**: Handwritten or drawn electronic signature with date.

---

## No Surprises Act Good Faith Estimate (GFE) Checklist

Under the federal No Surprises Act, providers must supply a written **Good Faith Estimate** to uninsured or self-pay clients (those not intending to submit claims to insurance) prior to scheduled services:

- Client name and DOB, plus provider name, NPI, EIN, and physical location.
- Clear description of expected services, expected CPT codes (e.g., `90791` intake + recurring `90837` sessions), and diagnosis code (or "to be determined at initial evaluation").
- Itemized expected charges and a realistic **12-month or defined session-block total** so you don't have to reissue a new GFE every month.
- Standard CMS disclaimer noting the estimate is not a contract and explaining the **$400 patient-provider dispute resolution threshold**.

---

## Quick Reference: Common CPT & Modifier Codes by Self-Pay Specialty

*(Informational administrative reference only — always verify current payer rules and state scope-of-practice guidelines.)*

| Specialty | Common CPT Codes | Key Modifiers / Extra Fields |
| :--- | :--- | :--- |
| **Mental Health** | `90791` (intake), `90834` (45m), `90837` (60m), `90847` (family) | `-95` (telehealth), POS `10` vs `11` |
| **Physical Therapy (PT)** | `97161–97163` (eval), `97110` (ther ex), `97140` (manual), `97530` | `GP` modifier, 8-minute rule units |
| **Speech Therapy (SLP)** | `92521–92524` (eval), `92507` (treatment) | `GN` modifier |
| **Medical Massage (LMT)** | `97124` (massage), `97140` (manual therapy) | **Referring Physician Name & NPI** + MD/DC/PT ICD-10 |
| **Acupuncture (LAc)** | `97810` + `97811` (no e-stim), `97813` + `97814` (with e-stim) | Initial 15-min vs each add-on 15-min line |
| **Chiropractic (DC)** | `98940` (1–2 reg), `98941` (3–4 reg), `98942` (5 reg), `98943` (extraspinal) | Exact spinal region count matching notes |

---

## Disclaimer

This repository is an administrative software and billing-format reference only and does not constitute medical, legal, HIPAA compliance, or coding advice.

## License

MIT
