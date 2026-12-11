# spreadcases

How It Spread: viral case library with spread timelines, mechanics and Spread Scores. spreadcases is a local forwarding client for the hosted MCP service at howitspread.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_cases`** — Search the How It Spread library of viral cases (films, products, memes, campaigns) by text, kind, mechanic or platform.
- **`get_case`** — One case: its dated spread timeline (seed, first amplifier, platform jumps, press, peak), Spread Score and citation. Required: `slug`.
- **`list_mechanics`** — The closed vocabulary of spread mechanics, each defined, with how many cases use it.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/spreadcases mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "spreadcases": {
      "command": "npx",
      "args": ["-y", "@reneturcios/spreadcases", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/spreadcases
docker run --rm ghcr.io/cloudcorprecords/spreadcases search_cases '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
spreadcases search_cases '{}'
spreadcases get_case '{"slug":"example-slug"}'
spreadcases --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://howitspread.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so spreadcases sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `spreadcases error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 3 tools.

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
