# @pipeworx/connecticut-charities

Connecticut charity campaign/registration-number status: for a named charity, its Connecticut charity registration number, the paid-solicitor campaigns run for it and each campaign's status and reported results, plus the status of solicitation credentials.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5749+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

Scope limit: this is campaign/registration-number status, not the registration roll. Connecticut does not publish the roll of registered charities as open data. A charity appears only if it used a registered paid solicitor, so no result is not evidence that a charity is unregistered.

## Tools

- `ct_charity_campaigns(name, status?, limit?)` — charity registration number (CHR), paid solicitor, campaign number, dates, status, and where reported gross revenue, expenses and the share retained by the charity.
- `ct_solicitation_credential(name | code, limit?)` — status and reason, effective and expiry dates for a solicitation notice credential.

## Auth

Keyless.

## Data sources

- Connecticut Department of Consumer Protection, Charitable Solicitation campaigns and registrations.

Live queries; nothing is stored.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "connecticut-charities": {
      "url": "https://gateway.pipeworx.io/connecticut-charities/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/connecticut-charities/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/connecticut-charities/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/connecticut-charities/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5749+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/ct_charity_campaigns \
  -H 'Content-Type: application/json' \
  -d '{"name":"American Red Cross","limit":3}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/ct_charity_campaigns`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-connecticut-charities` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/connecticut-charities/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "connecticut-charities": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-connecticut-charities"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Connecticut Charities data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
