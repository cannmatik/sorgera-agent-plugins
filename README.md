# Sorgera E-Invoicing Agent Plugins (`v1.3.0`)

Connect **Gemini CLI** and **Claude Code** to the [Sorgera Services](https://services.sorgera.com) Remote Streamable HTTP MCP server (`v1.3.0`, **15 annotated tools**). Validate **Peppol BIS 3.0/3.1**, **7 global PINT rule-packs** (`ae`, `aunz`, `sg`, `jp`, `my`, `om`, `eu`), **Germany ZUGFeRD 2.5 / XRechnung 3.0**, **France Factur-X 1.09.2 / FNFE CTC V1.4.0.04 / Flux 10 / CDAR**, and **Poland KSeF FA(3)** invoices, render **PDF & Hybrid PDF/A-3B** across **13 languages** (including bilingual Arabic-English RTL `ar-en`), convert CII to UBL, and look up Peppol participants from your coding agent.

This repository holds plugin manifests and agent instructions. All tools run on `https://services.sorgera.com/api/mcp` (backed by Sorgera **REST API `v3.1.2`**).

## Gemini CLI

```bash
gemini extensions install https://github.com/cannmatik/sorgera-agent-plugins
```

Gemini CLI prompts for an optional `SORGERA_API_TOKEN` during install.

## Claude Code

```bash
/plugin marketplace add cannmatik/sorgera-agent-plugins
/plugin install sorgera-einvoicing@sorgera
```

Set your token before launching Claude Code:

```bash
export SORGERA_API_TOKEN="<your-token>"
```

## Other MCP Clients

Add a Streamable HTTP MCP server with URL `https://services.sorgera.com/api/mcp` and header `Authorization: Bearer <token>`.

## Save a PDF from an invoice

Call `render_invoice_pdf` with the source `xml`, the requested `lang` (for example `ar-en` or `en`) and optionally a Studio `templateId` such as `sorgera-classic`. Use only invoices the user has authorized for cloud processing. Each successful call costs 3 credits.

Decode `result.structuredContent.pdfBase64` locally and verify the decoded bytes begin with `%PDF-`. Save to a new PDF file in the user's workspace and return the file or its path. Avoid pasting the Base64 payload or exposing the token. If the client cannot save files, use the [Node.js example](https://services.sorgera.com/docs/agents#render-invoice-pdf). Avoid repeating a charged call just to save the same file.

[Pricing](https://services.sorgera.com/pricing) and [Billing](https://services.sorgera.com/dashboard/payments) offer Office, Office Pack, Developer API and ERP API. One-time agent credit packs are separate.

## 15 Annotated MCP Tools (`v1.3.0`)

| Tool | Auth Needed | Unified Credits | Description |
|---|---|---|---|
| `lookup_peppol_participant` | No | `0` | Search 9M+ Peppol Participant Directory by name, scheme, or ID |
| `get_credit_rates` | No | `0` | Fetch live database-backed Unified Credit rates per operation |
| `get_compliance_changelog` | No | `0` | Fetch active standard versions, verification metadata & release notes |
| `list_credit_packages` | No | `0` | List one-time packs |
| `create_credit_topup` | Optional | Checkout | Generate a link after confirmation |
| `claim_agent_credits` | Claim token | Paid grant | Exchange the token once |
| `get_credit_balance` | Yes | `0` | Inspect Unified Credit Pool balance and active subscription |
| `validate_peppol` | Yes | `1` | Validate Peppol BIS 3.0 (`v3.0.22`) or BIS 3.1 (`v3.1.0`) UBL 2.1 XML |
| `validate_pint` | Yes | `1` | Validate Global PINT XML across `ae`, `aunz`, `sg`, `jp`, `my`, `om`, `eu` |
| `validate_germany` | Yes | `1` | Validate Germany ZUGFeRD 2.5 / XRechnung 3.0 (CII, UBL, or Hybrid PDF Base64) |
| `validate_france` | Yes | `1` | Validate France Factur-X 1.09.2 / FNFE CTC V1.4.0.04 (CII, UBL, or PDF Base64) |
| `validate_france_ereporting` | Yes | `1` | Validate French DGFiP Flux 10 E-Reporting & CDAR lifecycle XML |
| `validate_ksef` | Yes | `1` | Validate Poland KSeF FA(3) XML against official MF XSD |
| `convert_cii_to_ubl` | Yes | Live rate | Convert UN/CEFACT CII D22B XML to Peppol or XRechnung UBL 2.1 |
| `render_invoice_pdf` | Yes | `3` | Render PDF or Hybrid PDF/A-3B across 11 standards & 13 languages (incl. `ar-en` RTL) with optional Studio `templateId` |

Check `list_credit_packages` before offering a purchase. Only use a SKU returned by that call. If the list is empty, send the user to [Pricing](https://services.sorgera.com/pricing) for Developer API or ERP API. Office credits are web-only. A checkout link requires the buyer to complete payment.

`create_credit_topup` and `claim_agent_credits` change billing state. Ask before invoking them. Keep the claim token and returned API key private.

## Platform Alignment & Canonical 4-Tier Pricing

- **REST API:** `v3.1.2` (`https://services.sorgera.com/docs`)
- **Agent-Native CLI (`@sorgera/cli`):** GitHub source `v1.1.3`, check `npm view @sorgera/cli version` for npm (`https://www.npmjs.com/package/@sorgera/cli`)
- **On-Premise Enterprise Engine:** `v1.1.6` (`https://services.sorgera.com/on-premise`)
- **Remote MCP Server:** `v1.3.0` (`https://services.sorgera.com/api/mcp`)
- **Plans:**
  - **Free (`€0`):** Browser XML validation (up to 10 files), Peppol lookup, interactive Sorgera Studio canvas preview, and 25 starter credits.
  - **Office (`€19/mo` or `€29` 365-day pack):** Web & bulk ZIP watermark-free PDF/A-3B downloads + 2 Studio templates (API/CLI/MCP/`.sgtpl` locked).
  - **Developer API (`€99/mo`, 1,200 Unified Credits):** Full REST API `v3.1.2`, OAuth2, `@sorgera/cli`, Remote MCP `v1.3.0`, and 10 Studio templates.
  - **ERP API (`€249/mo`, 6,000 Unified Credits):** High-volume production API, CLI, OAuth2, Remote MCP, and 10 Studio templates.
  - **Enterprise & White-Label OEM:** Air-gapped On-Premise engine (`v1.1.6`), signed `.sgtpl` portability, embedded White-Label Studio, and multi-tenant Integrator/ASP sub-accounts (24h XML proof + 30-day Production Pilot credited 100% toward annual license).

## Links

- **Agent & MCP Documentation:** https://services.sorgera.com/docs/agents
- **Pricing & Unified Credits:** https://services.sorgera.com/pricing
- **On-Premise Enterprise:** https://services.sorgera.com/on-premise
- **White-Label OEM:** https://services.sorgera.com/white-label
- **Integrator & SAP Ecosystem Partners:** https://services.sorgera.com/partners
- **Contact:** info@sorgera.com

## License

MIT