# FineProxy MCP Server

Manage FineProxy datacenter proxies from Claude, Grok Build (formerly Cursor), VS Code, Codex and any other MCP client: check stock and prices, buy and renew proxies, manage the IP allowlist and credentials, read usage stats, diagnose failing requests and talk to support — in plain language.

- **Endpoint:** `https://fineproxy.org/account_new/api/v1/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0), stateless
- **Auth:** FineProxy API key as a Bearer token
- **Tools:** 57, grouped below
- **Registry name:** `org.fineproxy/mcp`
- **Docs:** [fineproxy.org/developers/docs/mcp](https://fineproxy.org/developers/docs/mcp/)

This is a hosted (remote) server: there is nothing to install or run locally. This repository holds the documentation and the [`server.json`](server.json) published to the [official MCP Registry](https://registry.modelcontextprotocol.io/?q=fineproxy).

## Quick start

### 1. Create an API key

Sign in to the FineProxy dashboard and open [Settings → API keys](https://fineproxy.org/account_new/settings#api-keys). The key starts with `fb_` and is shown only once.

Start with a **read-only key**:

| Scope | Gives access to |
|---|---|
| `customer:read` | Profile, login history |
| `wallet:read` | Balance, transactions, invoices |
| `services:read` | Services, IPs, proxy credentials |
| `catalog:read` | Products, countries, stock, quotes |
| `usage:read` *(optional)* | Traffic and error statistics |
| `tickets:read` *(optional)* | Support tickets |

Create a **separate key** with `services:write` and `wallet:spend` only when you want the agent to change services or spend money.

```bash
export FINEPROXY_API_KEY="fb_your_api_key"
```

### 2. Connect your client

<details open>
<summary><b>Grok Build (formerly Cursor)</b></summary>

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "fineproxy": {
      "url": "https://fineproxy.org/account_new/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer ${env:FINEPROXY_API_KEY}"
      }
    }
  }
}
```

Grok Build still reads the config from the `~/.cursor` folder. Restart the app from a terminal where `FINEPROXY_API_KEY` is set.
</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http --scope user fineproxy \
  https://fineproxy.org/account_new/api/v1/mcp \
  --header "Authorization: Bearer $FINEPROXY_API_KEY"
```

`--scope user` makes the server available in every project. Without it, Claude Code adds the server only for the current folder.
</details>

<details>
<summary><b>VS Code (Copilot agent mode)</b></summary>

`.vscode/mcp.json`:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "fineproxy_api_key",
      "description": "FineProxy API key (fb_..., without Bearer prefix)",
      "password": true
    }
  ],
  "servers": {
    "fineproxy": {
      "type": "http",
      "url": "https://fineproxy.org/account_new/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer ${input:fineproxy_api_key}"
      }
    }
  }
}
```

Enter the raw key (`fb_...`) at the prompt: the header template already adds `Bearer `.
</details>

<details>
<summary><b>Claude Desktop and other clients</b></summary>

Step-by-step guides for Claude Desktop, Cline, Windsurf, n8n, Codex CLI, Gemini CLI and generic clients: [fineproxy.org/developers/docs/mcp](https://fineproxy.org/developers/docs/mcp/#supported-clients).

Any client that supports remote MCP servers with custom headers works with the URL and header above.
</details>

### 3. Ask

```text
What is my FineProxy balance?
List my FineProxy services and when they expire.
Which countries can I buy datacenter proxies in?
Why did my requests fail yesterday?
Buy 100 German datacenter proxies for one month. Allow access from 203.0.113.10. Don't enable auto-renew.
```

## Tools

57 tools in these groups. Full reference with parameters and scopes: [fineproxy.org/developers/docs/mcp/tools](https://fineproxy.org/developers/docs/mcp/tools/).

| Group | Examples | Scopes |
|---|---|---|
| Catalog & buying | `list_catalog`, `list_countries`, `quote_composite`, `order_composite`, `buy_service` | `catalog:read`; buying adds `services:write` + `wallet:spend` |
| Services | `list_services`, `get_service`, `renew_service`, `set_auto_renew`, `add_ips`, `cancel_service` | `services:read` / `services:write`; `renew_service` and `add_ips` add `wallet:spend` |
| Proxy access | `list_proxy_ips`, `get_proxy_credentials`, `rotate_proxy_credentials`, `add_whitelist_ip`, `refresh_ips` | `services:read` / `services:write`; `refresh_ips` adds `wallet:spend` |
| Add-ons | `list_available_addons`, `purchase_addon`, `disable_addon` | `services:read` / `services:write`; `purchase_addon` adds `wallet:spend` |
| Usage analytics | `get_usage_overview`, `get_usage_timeseries`, `get_top_destinations`, `get_diagnostics`, `get_recommendations` | `usage:read` |
| Wallet & payments | `wallet_balance`, `list_ledger`, `list_invoices`, `init_deposit` | `wallet:read` / `wallet:deposit` |
| Account | `get_profile`, `get_my_ip`, `get_access_log` | `customer:read` |
| Support tickets | `list_tickets`, `get_ticket`, `create_ticket`, `reply_ticket`, `close_ticket` | `tickets:read` / `tickets:write` |

## Safety

- **Scopes decide what the agent can do.** A read-only key cannot change or buy anything.
- **Spending needs two scopes.** Tools that charge the wallet require both `services:write` and `wallet:spend`.
- **Irreversible actions need confirmation.** `cancel_service` and `disable_addon` require an explicit `confirm=true`.
- **Quotes are free; paid calls can carry the expected price.** `order_composite`, `order_dedicated`, `add_ips`, `refresh_ips` and `purchase_addon` take the price the agent expects to pay; if the actual price differs, nothing is charged. A retry with the same `idempotency_key` never charges twice.
- **`buy_service` and `renew_service` have no price guard.** They charge the catalog price or the price the service was bought at, so have the agent show you the price before you approve the call.
- **Don't auto-approve by `readOnlyHint`.** Review tool calls in your client before approving.
- **`services:read` exposes proxy logins and passwords.** Treat the key as a secret: keep it in an environment variable or your client's secret storage, never in a committed file.

More: [fineproxy.org/developers/docs/mcp/safety](https://fineproxy.org/developers/docs/mcp/safety/).

## Troubleshooting

| Symptom | Fix |
|---|---|
| `401 Unauthorized` | Key missing or wrong. If the client was launched from the Dock or Start menu, it may not see the environment variable — start it from a terminal. |
| `429 Too Many Requests` | Too many calls in a row. Wait a few seconds. |
| Order rejected: price changed | Request a new quote and order again. |
| Order rejected: minimum | Orders need at least 100 IPs in total. |
| Grok Build cloud agents don't see the server | They don't read `~/.cursor/mcp.json`; configure them separately. |

## Links

- [Developer portal](https://fineproxy.org/developers/)
- [MCP documentation](https://fineproxy.org/developers/docs/mcp/)
- [Integration hub](https://fineproxy.org/integration-hub/) — setup guides for browsers, antidetect browsers and automation tools
- [Dashboard MCP setup](https://fineproxy.org/account_new/mcp)
- Support: open a ticket in the [dashboard](https://fineproxy.org/account_new/) (or ask the agent to call `create_ticket`), or write to [support@fineproxy.org](mailto:support@fineproxy.org)

## License

Documentation and registry metadata in this repository are released under the [MIT License](LICENSE). Use of the FineProxy service is subject to the FineProxy Terms of Service.
