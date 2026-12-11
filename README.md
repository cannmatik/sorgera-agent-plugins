# Sorgera E-Invoicing Plugins

Connect Gemini CLI and Claude Code to the [Sorgera](https://services.sorgera.com) remote MCP server. Validate Peppol BIS 3.0/3.1, 7 PINT rule packs, ZUGFeRD 2.5, XRechnung 3.0, Factur-X 1.09 and KSeF FA(3) invoices, convert CII to UBL, and look up Peppol participants from your coding agent.

This repository holds only plugin manifests and agent instructions. All tools run on `https://services.sorgera.com/api/mcp`.

## Gemini CLI

```bash
gemini extensions install https://github.com/cannmatik/sorgera-agent-plugins
```

Gemini CLI asks for an optional `SORGERA_API_TOKEN` during install.

## Claude Code

```bash
/plugin marketplace add cannmatik/sorgera-agent-plugins
/plugin install sorgera-einvoicing@sorgera
```

Set the token in your shell before starting Claude Code:

```bash
export SORGERA_API_TOKEN="<your-token>"
```

## Other MCP clients

Add a Streamable HTTP server with URL `https://services.sorgera.com/api/mcp` and, for paid tools, the header `Authorization: Bearer <token>`.

## Tools

| Tool | Token needed |
|---|---|
| `lookup_peppol_participant`, `get_credit_rates`, `get_compliance_changelog` | No (free) |
| `validate_peppol`, `validate_pint`, `validate_germany`, `validate_france`, `validate_france_ereporting`, `validate_ksef`, `convert_cii_to_ubl`, `get_credit_balance` | Yes |

All tools are read-only. Broken or wrong-format files are rejected before any credit is used. Get a token at https://services.sorgera.com/dashboard and see prices at https://services.sorgera.com/pricing.

## Links

- Documentation: https://services.sorgera.com/docs/agents
- CLI: https://www.npmjs.com/package/@sorgera/cli
- Contact: info@sorgera.com

## License

MIT
