# Sorgera E-Invoicing (Gemini CLI Extension v1.3.0)

This extension connects Gemini CLI to the Sorgera Remote Streamable HTTP MCP server (`v1.3.0`, 15 annotated tools) at `https://services.sorgera.com/api/mcp`.

## When to use it

Use these tools when the user works with electronic invoices: UBL 2.1, UN/CEFACT CII, ZUGFeRD 2.5 or Factur-X 1.09.2 Hybrid PDF/A-3B files, Global PINT rule-packs, or Polish KSeF FA(3) XML.

## Tool routing (15 Annotated Tools)

| Task / Jurisdiction | Tool | Credits |
|---|---|---|
| EU Peppol BIS Billing 3.0 / 3.1 (UBL 2.1) | `validate_peppol` | 1 |
| Global PINT (`ae`, `aunz`, `sg`, `jp`, `my`, `om`, `eu`) | `validate_pint` | 1 |
| Germany ZUGFeRD 2.5 / XRechnung 3.0 | `validate_germany` | 1 |
| France Factur-X 1.09.2 / FNFE CTC V1.4.0.04 / CDAR | `validate_france` | 1 |
| France DGFiP Flux 10 E-Reporting / CDAR | `validate_france_ereporting` | 1 |
| Poland KSeF FA(3) | `validate_ksef` | 1 |
| Convert UN/CEFACT CII D22B to Peppol or XRechnung UBL 2.1 | `convert_cii_to_ubl` | Live rate (`get_credit_rates`) |
| Render PDF or Hybrid PDF/A-3B (11 standards, 13 languages incl. `ar-en` RTL, optional Studio `templateId`) | `render_invoice_pdf` | 3 |
| Check Unified Credit Pool balance & subscription | `get_credit_balance` | 0 (token required) |
| Search 9M+ Peppol Participant Directory | `lookup_peppol_participant` | 0 (no token required) |
| Fetch live database-backed Unified Credit rates | `get_credit_rates` | 0 (no token required) |
| Fetch active compliance standard versions & release notes | `get_compliance_changelog` | 0 (no token required) |
| List one-time credit packs | `list_credit_packages` | 0 |
| Create a checkout link after confirmation | `create_credit_topup` | No automatic charge |
| Exchange a paid claim token once | `claim_agent_credits` | Keep the returned key private |

Check `list_credit_packages` before offering a purchase. Only use a SKU returned by that call. If the list is empty, send the user to [Pricing](https://services.sorgera.com/pricing) for Developer API or ERP API. Office credits are web-only. A checkout link requires the buyer to complete payment.

Never display claim tokens or API keys. Confirm intent before creating a checkout or claiming credits.

## Cost and authentication

- `lookup_peppol_participant`, `get_credit_rates`, and `get_compliance_changelog` cost 0 Unified Credits and work without a token.
- Validation tools (`1 credit`), `render_invoice_pdf` (`3 credits`), `convert_cii_to_ubl`, and `get_credit_balance` require `SORGERA_API_TOKEN` on an eligible API plan (`Developer API €99/mo`, `ERP API €249/mo`, or `Enterprise & White-Label OEM`).
- Invalid or malformed XML submissions are rejected before any credit is charged.
- If a tool returns 401, ask the user to set a token from https://services.sorgera.com/dashboard. If it returns 403 with `topUpUrl`, direct them to https://services.sorgera.com/pricing.

## Save a PDF from an invoice

Call `render_invoice_pdf` with the source `xml`, the requested `lang` (for example `ar-en` or `en`) and optionally a Studio `templateId` such as `sorgera-classic`. Use only invoices the user has authorized for cloud processing. Each successful call costs 3 credits.

Decode `result.structuredContent.pdfBase64` locally and verify the decoded bytes begin with `%PDF-`. Save to a new PDF file in the user's workspace and return the file or its path. Avoid pasting the Base64 payload or exposing the token. If the client cannot save files, use the [Node.js example](https://services.sorgera.com/docs/agents#render-invoice-pdf). Avoid repeating a charged call just to save the same file.

## Repair loop

When a validator returns `isValid: false`, read the structured rule IDs and XPaths, fix the XML, and validate again. Do not invent rule IDs; quote the exact rule IDs returned.