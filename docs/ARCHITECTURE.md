# Architecture

```text
src/
├── index.ts                  # MCP server entry point + tool registry
├── config.ts                 # Environment variable loading (PCBWAY_API_KEY required)
├── client.ts                 # Simple api-key auth, POST-only client
├── types.ts                  # Full TypeScript interfaces matching PCBWay API
├── enums.ts                  # ShipType / PayType values
└── resources/
    ├── PcbQuote.ts           # POST /api/Pcb/PcbQuotation
    ├── SmtQuote.ts           # POST /api/SMT/SMTQuotation
    ├── OrderProcess.ts       # POST /api/Pcb/QueryOrderProcess
    ├── OrderDetails.ts       # POST /api/Pcb/CheckOrderDetails
    ├── Shipping.ts           # POST /api/Pcb/GetFreightByOrder
    ├── Account.ts            # POST /api/Account/QueryBalance
    ├── PlaceOrder.ts         # POST /api/Pcb/PlaceOrder
    ├── ConfirmOrder.ts       # POST /api/Pcb/ConfirmOrder
    ├── CancelOrder.ts        # POST /api/Pcb/CancelOrder
    ├── CheckTGroupOrder.ts   # POST /api/Pcb/CheckTGroupOrder
    ├── PayTGroupOrder.ts     # POST /api/Pcb/PayTGroupOrder
    ├── CancelTGroupOrder.ts  # POST /api/Pcb/CancelTGroupOrder
    ├── CheckGroupOrder.ts    # POST /api/Pcb/CheckGroupOrder
    ├── GetCountries.ts       # POST /api/Address/GetCountry
    ├── GetStates.ts          # POST /api/Address/GetState
    ├── GetCities.ts          # POST /api/Address/GetCity
    └── common.ts             # PCB_DEFAULTS: null-fill for optional advanced fields
```

Data flow: MCP tool call → `index.ts` switch → resource class method →
`PcbWayClient.request()` → PCBWay API → resource formats Markdown → tool result
`{ content: [{ type: "text", text }] }`.

- The client sends every request as `POST` with a JSON body and the `api-key`
  header. No App ID, HMAC signing, or timestamp is used.
- The client retries network errors, timeouts, HTTP 5xx, and HTTP 429 up to
  `PCBWAY_MAX_RETRIES` times with exponential backoff from
  `PCBWAY_BASE_DELAY_MS`. Other 4xx responses and PCBWay `Status: "error"`
  envelopes are not retried.
- `config.ts` loads `.env` from the working directory via `dotenv` and reads
  `PCBWAY_API_KEY` (required), `PCBWAY_BASE_URL`, `PCBWAY_MAX_RETRIES`,
  `PCBWAY_BASE_DELAY_MS`, and `PCBWAY_TIMEOUT_MS`.
- Input validation uses Zod schemas in each resource; the server returns tool
  errors as `Error: <message>` with `isError: true`.
- Tool result formatting includes `🚀 Express`, `📦 Standard`, or `⚡ Economy`
  labels and a `⚠️` note for DHL remote-area surcharge flags where applicable.

New endpoints follow the layout in [AGENTS.md](../AGENTS.md): add interfaces to
`types.ts`, a class in `src/resources/`, registration in `index.ts`, and tests
in `src/__tests__/`.
