---
name: sorgera-einvoicing
description: Use when the user works with electronic invoices (UBL 2.1, CII, ZUGFeRD or Factur-X hybrid PDF, XRechnung, KSeF FA(3), Peppol, PINT) and needs to validate them, fix rule errors, convert CII to UBL, or check whether a company is reachable on Peppol.
---

# Sorgera E-Invoicing

The `sorgera` MCP server (`https://services.sorgera.com/api/mcp`) ships with this plugin.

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
- Validation tools and `get_credit_balance` need the `SORGERA_API_TOKEN` environment variable. Check the price first with `get_credit_rates`.
- Broken or wrong-format files are rejected before any credit is used.
- On 401, ask the user to create a token at https://services.sorgera.com/dashboard and export `SORGERA_API_TOKEN`. On 403 with `topUpUrl`, point them to https://services.sorgera.com/pricing.

## Repair loop

When a validator returns `isValid: false`, read the structured rule IDs and XPaths, fix the XML, and validate again. Quote the returned rule IDs; do not invent them.

## Command-line alternative

For CI scripts, `npx @sorgera/cli validate peppol --file invoice.xml --json` returns the same results with exit codes `0` (valid), `2` (rule errors) and `1` (auth or system error).
