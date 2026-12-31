# pcbway-mcp-server

[![CI](https://github.com/singlebarrellabs/pcbway-mcp-server/actions/workflows/ci.yml/badge.svg)](https://github.com/singlebarrellabs/pcbway-mcp-server/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/pcbway-mcp-server)](https://www.npmjs.com/package/pcbway-mcp-server)
[![License](https://img.shields.io/github/license/singlebarrellabs/pcbway-mcp-server)](LICENSE)

Model Context Protocol (MCP) server for PCBWay: PCB and assembly quotes,
orders, shipping, and account.

Status: 0.x. Released under the MIT license.

## Requirements

- Node.js 24 or newer
- A PCBWay Partner account with an API key; request one from PCBWay partner
  support

## Install

```bash
npm install -g pcbway-mcp-server
```

Installing exposes the `pcbway-mcp` executable. Without a global install, run
the package directly with `npx pcbway-mcp-server`.

## Smallest example

Ask the connected assistant to call `pcb_quote` with a board and destination:

```json
{
  "Country": "UNITED STATES OF AMERICA",
  "CountryCode": "US",
  "ShipType": 1,
  "Postalcode": "80202",
  "City": "Denver",
  "Length": 100,
  "Width": 100,
  "Qty": 5,
  "Layers": 2
}
```

A successful call returns Markdown text in the tool result:

```text
## PCB Quotation Results

**📦 Standard** — $<price> | Build: <days> days (<build text>)

### Shipping
Cost: $<cost> | Days: <ship days> | Weight: <grams>g
```

The response has one priced line per build speed returned by PCBWay
(`**🚀 Express**`, `**📦 Standard**`, or `**⚡ Economy**`), plus a `### Shipping`
section when the quote includes freight. A failed call returns `Error: <message>`
with `isError: true`. See [docs/TOOLS.md](docs/TOOLS.md) for every argument,
default, and endpoint.

## Capabilities

All tools return Markdown text. Read-only tools query PCBWay; write tools change
real orders or account state.

| Tool | Purpose | Side effect |
| --- | --- | --- |
| `pcb_quote` | PCB manufacturing price quote | Read |
| `smt_quote` | Surface-mount technology (SMT) assembly quote | Read |
| `order_process` | Fabrication status and completed steps | Read |
| `order_details` | Full order details and PCB parameters | Read |
| `shipping_freight` | Shipping cost before payment | Read |
| `account_balance` | Balance, coupon value, and points | Read |
| `place_order` | Add a PCB order to the cart | Creates cart order |
| `confirm_order` | Confirm orders and pay | Payment |
| `cancel_order` | Cancel an existing order | Cancels order |
| `check_tgroup_order` | Awaiting-payment package details | Read |
| `pay_tgroup_order` | Pay an awaiting-payment package | Payment |
| `cancel_tgroup_order` | Cancel an awaiting-payment package | Cancels package |
| `check_group_order` | Confirmed package details | Read |
| `get_countries` | Supported countries | Read |
| `get_states` | States / provinces for a country | Read |
| `get_cities` | Cities and postal codes | Read |

## Configuration

Set the API key and optional overrides in the environment:

```bash
export PCBWAY_API_KEY=your_api_key
# Optional:
export PCBWAY_BASE_URL=https://api-partner.pcbway.com
export PCBWAY_MAX_RETRIES=3
export PCBWAY_BASE_DELAY_MS=500
export PCBWAY_TIMEOUT_MS=30000
```

A `.env` file in the working directory is loaded automatically. The PCBWay
Partner API uses a single `api-key` header; no App ID, HMAC signing, or
timestamp is required.

Add the server to an MCP client:

```json
{
  "mcpServers": {
    "pcbway": {
      "command": "npx",
      "args": ["-y", "pcbway-mcp-server"],
      "env": {
        "PCBWAY_API_KEY": "your_api_key"
      }
    }
  }
}
```

Optional variables (`PCBWAY_MAX_RETRIES`, `PCBWAY_BASE_DELAY_MS`,
`PCBWAY_TIMEOUT_MS`, `PCBWAY_BASE_URL`) can be added under `env`. Never hardcode
credentials in configs that are shared or committed.

Run `pcbway-mcp --help` (or `npx pcbway-mcp-server --help`) for the command and
environment summary.

## Security

- Keep `PCBWAY_API_KEY` in the environment or an untracked `.env` file; never
  commit it or put it in shared client configs.
- The key is sent as the `api-key` header to `PCBWAY_BASE_URL` (default
  `https://api-partner.pcbway.com`).
- `place_order`, `confirm_order`, `pay_tgroup_order`, `cancel_order`, and
  `cancel_tgroup_order` act on your real PCBWay account and may move money or
  cancel fabrication. Confirm before an assistant invokes them.

## Deeper docs

- [docs/TOOLS.md](docs/TOOLS.md): all 16 tools, arguments, defaults, and PCBWay
  API endpoint mapping.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): source layout, data flow, client
  retries, and configuration loading.
- [docs/RELEASING.md](docs/RELEASING.md): release channels, version rule, and
  publishing guard for maintainers.
- [AGENTS.md](AGENTS.md): repository conventions for contributors and agents.

## Troubleshooting

- `Configuration error: Missing PCBWAY_API_KEY environment variable. Set it to
  your PCBWay Partner API Key.`: set `PCBWAY_API_KEY` and restart the client.
- `Error: HTTP 4xx ...`: request rejected by PCBWay; check the arguments and API
  key. Non-429 4xx responses and PCBWay API errors are not retried.
- `Error: Request timed out` or network errors: the client retries network
  errors, timeouts, HTTP 5xx, and HTTP 429 up to `PCBWAY_MAX_RETRIES` times with
  exponential backoff. Raise `PCBWAY_TIMEOUT_MS` if the API is slow.
- Report issues at <https://github.com/singlebarrellabs/pcbway-mcp-server/issues>.

## Development and contributing

```bash
git clone https://github.com/singlebarrellabs/pcbway-mcp-server.git
cd pcbway-mcp-server
npm ci
npm run check
npm run build
node dist/index.js --help
```

`npm run check` runs typecheck, lint, and tests. `npm run lint` runs Biome and
markdownlint-cli2. Open an issue or draft pull request at
<https://github.com/singlebarrellabs/pcbway-mcp-server>.

## License

Released under the MIT license. See [LICENSE](LICENSE).
