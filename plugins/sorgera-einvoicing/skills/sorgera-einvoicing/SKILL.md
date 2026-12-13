---
name: sorgera-einvoicing
description: Use when the user works with electronic invoices (UBL 2.1, UN/CEFACT CII, ZUGFeRD 2.5 or Factur-X 1.09.2 Hybrid PDF/A-3B, XRechnung 3.0, KSeF FA(3), Peppol BIS 3.0/3.1, 7 PINT jurisdictions) and needs to validate XML, repair Schematron errors, render branded 13-language PDF/A-3B (render_invoice_pdf), convert CII to UBL, or look up Peppol participants.
---

# Sorgera E-Invoicing (MCP v1.3.0 - 15 Annotated Tools)

The `sorgera` Streamable HTTP MCP server (`https://services.sorgera.com/api/mcp`) ships with this plugin.

## Tool routing

| Task / Jurisdiction | Tool |
|---|---|
| EU Peppol BIS Billing 3.0 / 3.1 (UBL 2.1) | `validate_peppol` |
| Global PINT (`ae`, `aunz`, `sg`, `jp`, `my`, `om`, `eu`) | `validate_pint` |
| Germany ZUGFeRD 2.5 / XRechnung 3.0 | `validate_germany` |
| France Factur-X 1.09.2 / FNFE CTC V1.4.0.04 / CDAR | `validate_france` |
| France DGFiP Flux 10 E-Reporting / CDAR | `validate_france_ereporting` |
| Poland KSeF FA(3) | `validate_ksef` |
| Convert CII D22B to Peppol or XRechnung UBL 2.1 | `convert_cii_to_ubl` |
| Render PDF or Hybrid PDF/A-3B (`lang`: 13 languages incl. `ar-en` RTL, optional `templateId`, 3 Unified Credits) | `render_invoice_pdf` |
| Inspect Unified Credit balance & active subscription | `get_credit_balance` |
| Search 9M+ Peppol Participant Directory (0 credits) | `lookup_peppol_participant` |
| Fetch live Unified Credit product rates (0 credits) | `get_credit_rates` |
| Fetch live compliance standard versions & changelog (0 credits) | `get_compliance_changelog` |
| List one-time packs | `list_credit_packages` |
| Generate a checkout link after confirmation | `create_credit_topup` |
| Exchange a paid claim token once | `claim_agent_credits` |

Check `list_credit_packages` before offering a purchase. Only use a SKU returned by that call. If the list is empty, send the user to [Pricing](https://services.sorgera.com/pricing) for Developer API or ERP API. Office credits are web-only. A checkout link requires the buyer to complete payment.

Never display claim tokens or API keys. Confirm intent before creating a checkout or claiming credits.

## Cost and authentication

- `lookup_peppol_participant`, `get_credit_rates`, and `get_compliance_changelog` are free (0 Unified Credits) and work without a token.
- Validators (`1 credit`), `render_invoice_pdf` (`3 credits`), `convert_cii_to_ubl`, and `get_credit_balance` require `SORGERA_API_TOKEN`.
- Invalid or malformed XML files are rejected before any credit is consumed.
- On 401, ask the user to create a token at https://services.sorgera.com/dashboard and export `SORGERA_API_TOKEN`. On 403 with `topUpUrl`, point them to https://services.sorgera.com/pricing.

## Save a PDF from an invoice

Call `render_invoice_pdf` with the source `xml`, the requested `lang` (for example `ar-en` or `en`) and optionally a Studio `templateId` such as `sorgera-classic`. Use only invoices the user has authorized for cloud processing. Each successful call costs 3 credits.

Decode `result.structuredContent.pdfBase64` locally and verify the decoded bytes begin with `%PDF-`. Save to a new PDF file in the user's workspace and return the file or its path. Avoid pasting the Base64 payload or exposing the token. If the client cannot save files, use the [Node.js example](https://services.sorgera.com/docs/agents#render-invoice-pdf). Avoid repeating a charged call just to save the same file.

## Repair loop

When a validator returns `isValid: false`, read the structured rule IDs and XPaths, fix the XML, and validate again. Quote the returned rule IDs; do not invent them.

## Command-line & On-Premise parity

For CI/CD or 100% air-gapped local execution (`On-Premise Engine v1.1.6`), `npx @sorgera/cli` against `REST API v3.1.2` or `http://127.0.0.1:8080` returns deterministic JSON with exit codes `0` (valid), `2` (rule errors), and `1` (auth or transport error).