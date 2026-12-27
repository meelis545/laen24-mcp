<p align="center"><img src="icon.png" width="120" height="120" alt="Laen24 logo"></p>

[![Laen24 MCP connector](https://glama.ai/mcp/connectors/com.laen24/mcp-server/badges/score.svg)](https://glama.ai/mcp/connectors/com.laen24/mcp-server)

# Laen24 MCP Server

Would a €1,500 loan over 12 months fit a lender’s published terms? And was the APR on its website calculated for that same amount and term?

Laen24 lets your AI assistant check both questions against selected Estonian credit products. It separates confirmed matches from products with missing information. Each result includes sources and check dates so you can see where the figures came from.

The connector returns results in Estonian. You can use it without a Laen24 account or API key. This repository contains connection settings and documentation for the hosted service.

- **Server URL:** `https://laen24.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none
- **Registry name:** `com.laen24/mcp-server`
- **Documentation:** [laen24.com/mcp-server](https://laen24.com/mcp-server/) (in Estonian)

**What you can check**

- Find products whose published amount and term ranges cover your request.
- Distinguish fixed-term loans from open-ended credit accounts.
- Read the assumptions behind a representative APR example. In Estonia, APR is known as KKM (*krediidi kulukuse määr*).

**Try it in Estonian**

1. Millised võrdluses olevad väikelaenud lubavad avaldatud tingimuste järgi 1500 eurot 12 kuuks? Näita eraldi pakkumised, mille tähtaeg pole teada.
2. Millistel pakkujatel on tähtajatu krediidikonto? Näita ka iga kirje allikat ja kontrollkuupäeva.
3. Vali võrdlusest üks väikelaen. Näita, millise summa ja tähtaja põhjal selle KKM-i tüüpnäide arvutati.

**How to interpret the results**

A match means the published figures cover your filters. A lender sets individual terms after reviewing an application. Laen24 covers selected providers and may earn referral fees through its website. Partner agreements decide which providers are included; they do not change the order or the figures. The connector lists products alphabetically within groups. It does not take applications or make credit decisions.

## Tools

| Tool | What it does |
|---|---|
| `list_providers` | Lists selected providers and product IDs, with published ranges and sources. |
| `compare_loans` | Checks an amount and an optional repayment period. Returns confirmed matches and entries with missing information separately. |
| `get_loan_terms` | Looks up one product by ID and shows its published terms, limitations and source dates. |

All three tools only read public information.

### Reading a response

- Amounts are strings in euros, such as `"1500.00"`. Input amounts are whole euros, not cents.
- A `null` value has a reason in `null_reasons`: `UNKNOWN`, `CONFLICTING`, `NOT_APPLICABLE` or `STALE`.
- `evidence` lists the source URL and the date each field was last checked. Figures checked more than 60 days ago carry a warning. Figures older than 90 days are left out.
- `total_repayment` is always `null`, because providers do not publish a total for the amount and term you choose.

## Connect

In your MCP client, add a remote server using the URL above. Choose Streamable HTTP and no authentication. Start a new conversation and ask the assistant to list the available providers. If the connection fails, check the exact hostname and path against the documentation.

Copy the server URL exactly as shown. Use HTTPS, leave out www and do not add a trailing slash after /mcp. The documentation page is for your browser. Paste the server URL into your MCP client.

### Claude Code

```bash
claude mcp add --transport http laen24 https://laen24.com/mcp
```

### Codex CLI

```bash
codex mcp add laen24 --url https://laen24.com/mcp
```

### Project file

Claude Code also reads [`.mcp.json`](.mcp.json) from the project folder:

```json
{
  "mcpServers": {
    "laen24": {
      "type": "http",
      "url": "https://laen24.com/mcp"
    }
  }
}
```

The connection was tested with Claude Code and Codex CLI. Other clients that support Streamable HTTP can use the same URL, but we have not tested them yet.

### Plugin

This repository also works as a Claude Code plugin with the server settings and a short skill:

```
/plugin marketplace add meelis545/laen24-mcp
/plugin install laen24@laen24
```

## Troubleshooting

| Response | Meaning |
|---|---|
| 301 or 404 | The URL has a trailing slash, `www` or a typo. Use `https://laen24.com/mcp`. |
| 405 | The address was opened in a browser. The server only answers `POST`. |
| 406 | The client must accept both `application/json` and `text/event-stream`. |
| 429 | A limit was reached: about 60 requests a minute per address, or the daily limit of the service. Wait for the time in `Retry-After`. |
| `isError` with a code | An argument is invalid. The message says which one and what to use instead. |

## Privacy and support

Only send the filters needed for the comparison. Leave out names, ID numbers, income, bank statements and account details. If a figure looks wrong, send the product name and public source URL to the support address below. Please keep personal financial information out of public GitHub issues.

The server does not store your amounts, terms, questions or answers. It keeps daily totals of calls per tool and result type. Cloudflare uses the IP address for a one-minute rate limit. Details are in the [data section of the documentation](https://laen24.com/mcp-server/#andmed).

Laen24 is run by Credit Season OÜ. Support: [info@laen24.com](mailto:info@laen24.com)
