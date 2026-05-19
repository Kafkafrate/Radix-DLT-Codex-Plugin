# Astrolescent MCP Reference

Source docs: https://docs.astrolescent.com/astrolescent-docs/infrastructure/mcp

## Supported Tools

- `price`
  - returns current ASTRL price data in XRD and USD, plus recent percentage changes
- `quote`
  - returns buy, sell, or swap quotes for ASTRL-related trades and includes the fields needed for follow-up execution
- `apy`
  - returns current ASTRL staking APYs and related reward data

## Documented Remote Setup

The Astrolescent docs publish this remote MCP endpoint:

- `https://mcp.astrolescent.com/sse`

Their client examples use `npx` with `mcp-remote` pointed at that SSE URL. In this plugin bundle, the `.mcp.json` entry adds `-y` to make the `npx` install non-interactive inside Codex.
