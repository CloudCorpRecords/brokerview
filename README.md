# brokerview

Broker instruments, live quotes, account types and market insights, rebuilt. brokerview is a local forwarding client for the hosted MCP service at gccbrokers.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`list_instruments`** — Lists the instruments GCC Brokers offers (forex pairs, metals, indices, commodities, crypto CFDs, futures, perpetuals), each with its gccbrokers.com page. Required: `language`.
- **`get_instrument`** — Trading specifications for one GCC Brokers instrument as clients trade it on the Standard account: contract size, minimum/maximum lot and lot step, margin, swap long/short and multi-night rollover days, and weekly trading hours in UTC. Required: `instrument`, `language`.
- **`get_prices`** — Latest bid and ask quotes for up to 10 GCC Brokers instruments as streamed on the Standard account, with the quote time in UTC. Required: `instruments`, `language`.
- **`get_account_types`** — The GCC Brokers live account types (Standard, Pro, Zero) with minimum deposit, pricing, typical spreads (last month, measured on the platform), commission, leverage and stop-out level, plus the Accounts page FAQ. Required: `language`.
- **`get_company_info`** — Who GCC Brokers is: the licensed entity, regulator and licence number (with the public register to verify it), the other companies behind the brand, the Dubai representative office, client protections and their limits, and contact pages. Required: `language`.
- **`get_economic_calendar`** — Scheduled macroeconomic releases (CPI, payrolls, central-bank decisions, PMIs…) with time in UTC, currency, forecast, previous and actual values. Required: `min_importance`, `language`.
- **`list_insights`** — Market analysis articles published by GCC Brokers, newest first, with title, summary, date and link. Required: `limit`, `language`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/brokerview mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "brokerview": {
      "command": "npx",
      "args": ["-y", "@reneturcios/brokerview", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/brokerview
docker run --rm ghcr.io/cloudcorprecords/brokerview list_instruments '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
brokerview list_instruments '{"language":"en"}'
brokerview get_instrument '{"instrument":"test instrument","language":"en"}'
brokerview --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `BROKERVIEW_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://gccbrokers.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so brokerview sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `brokerview error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 7 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
