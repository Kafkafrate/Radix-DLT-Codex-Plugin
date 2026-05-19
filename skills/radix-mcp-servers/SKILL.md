---
name: radix-mcp-servers
description: Curated Radix MCP server selection and configuration guidance. Use when choosing, installing, wiring, or reviewing Radix-specific MCP servers in Codex or other MCP clients, especially for Astrolescent market data or SBOR schema generation on Radix DLT.
---

Use `references/server-catalog.md` first.

## Server Selection

- Choose `astrolescent` when the task needs ASTRL price data, swap quotes, or staking APY from the Astrolescent platform.
- Choose `sbor-ez-mode` when the task needs a schema generated for a Radix package address.
- Use `references/source-readme.md` for the ecosystem list that this skill was derived from.

## Configuration Rules

- Reuse the JSON snippets from `references/server-catalog.md` or the plugin-level `.mcp.json` instead of rewriting MCP configs by hand.
- The plugin-level `.mcp.json` bundles `astrolescent` and `sbor-ez-mode`.
- These are third-party servers. Expect `npx` download and execution on first use, plus network calls to their backing services.
- If the task shifts from server setup into Radix protocol work, pair this skill with `radix-context`.
- If the task shifts into application code using published Radix TypeScript packages, pair this skill with `radix-web3`.

## References

- `references/server-catalog.md` is the primary source-derived summary.
- `references/astrolescent-readme.md` and `references/sbor-ez-mode-readme.md` preserve the upstream install snippets.
