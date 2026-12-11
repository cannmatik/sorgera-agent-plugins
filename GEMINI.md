# Sorgera E-Invoicing (Gemini CLI extension)

This extension connects Gemini CLI to the Sorgera remote MCP server at `https://services.sorgera.com/api/mcp`.

## When to use it

Use these tools when the user works with electronic invoices: UBL 2.1, UN/CEFACT CII, ZUGFeRD or Factur-X hybrid PDFs, or Polish KSeF FA(3) XML.

## Tool routing

| Invoice | Tool |
|---|---|
| EU Peppol BIS Billing 3.0 / 3.1 (UBL 2.1) | `validate_peppol` |
| PINT (`ae`, `aunz`, `sg`, `jp`, `my`, `om`, `eu`) | `validate_pint` |
| Germany ZUGFeRD 2.5 / XRechnung 3.0 | `validate_germany` |
| France Factur-X 1.09 / CTC / CDAR | `validate_france` |
| France Flux 10 e-reporting (`<Report>`) or lifecycle (`<CDAR>`) | `validate_france_ereporting` |
| Poland KSeF FA(3) | `validate_ksef` |
| CII D22B to UBL 2.1 | `convert_cii_to_ubl` |
| Is this company reachable on Peppol? | `lookup_peppol_participant` |

## Cost and authentication

- `lookup_peppol_participant`, `get_credit_rates` and `get_compliance_changelog` are free and work without a token.
- Validation tools and `get_credit_balance` need `SORGERA_API_TOKEN`. Check the price first with `get_credit_rates`.
- Broken or wrong-format files are rejected before any credit is used.
- If a tool returns 401, ask the user to set a token from https://services.sorgera.com/dashboard. If it returns 403 with `topUpUrl`, point them to https://services.sorgera.com/pricing.

## Repair loop

When a validator returns `isValid: false`, read the structured rule IDs and XPaths, fix the XML, and validate again. Do not invent rule IDs; quote the ones returned.
