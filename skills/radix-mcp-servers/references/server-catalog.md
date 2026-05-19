# Radix MCP Server Catalog

This file is a generated summary based on `xstelea/awesome-radix-mcp-servers`, its packaged server READMEs, and the source entrypoints for the referenced servers.

## Bundled Installable Servers

### `astrolescent`

- Best for: ASTRL price checks, swap quotes, and staking APY on Radix DLT
- Remote endpoint: `https://mcp.astrolescent.com/sse`
- Bundled install snippet:

```json
{
  "mcpServers": {
    "astrolescent": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.astrolescent.com/sse"]
    }
  }
}
```

- Tool behavior from current docs:
  - `price` returns ASTRL price data in XRD and USD with 24H and 7 day deltas
  - `quote` returns buy, sell, or swap quotes and includes the data needed to execute the swap afterwards
  - `apy` returns current ASTRL staking APYs and related reward data
- Docs source: [Astrolescent MCP docs](https://docs.astrolescent.com/astrolescent-docs/infrastructure/mcp)

### `sbor-ez-mode`

- Best for: generating a schema for a Radix package address
- Install snippet:

```json
{
  "mcpServers": {
    "sbor-ez-mode": {
      "command": "npx",
      "args": ["-y", "sbor-ez-mode-mcp-server"]
    }
  }
}
```

- Exposed tool: `generate schema`
- Tool behavior from source:
  - accepts a `packageAddress`
  - sends a POST request to the upstream schema generation endpoint
  - returns the generated schema text or upstream error text

## Practical Guidance

- Reuse the plugin-level `.mcp.json` when you want the bundled `astrolescent` and `sbor-ez-mode` servers available in Codex.
- These servers are third-party and run via `npx`, so expect a download on first use.
- After choosing a server:
  - use `radix-context` for protocol questions
  - use `radix-web3` for application-package questions
