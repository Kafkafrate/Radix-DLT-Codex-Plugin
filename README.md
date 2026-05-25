# Radix DLT Codex Plugin

![Radix DLT plugin for Codex](assets/radix-dlt-plugin-for-codex.png)

This repository is a Codex plugin bundle for Radix DLT builders. It packages protocol references, SDK/package guidance, agent transaction workflow guidance, and curated MCP server configuration.

The plugin builds on material from:

- `xstelea/radix-context`
- `xstelea/radix-web3.js`
- `xstelea/awesome-radix-mcp-servers`

It also packages the newer `rdx-cli`, Radix Agent Protocol, standalone Subintent, and x402-style payment flow material from `xstelea/radix-web3.js` for non-custodial agent transaction workflows.

## Included Skills

- `radix-context`
  - deep Radix, Scrypto, Effect, and transaction references
- `radix-web3`
  - package-level guidance for the `radix-web3.js` monorepo
- `radix-agent-workflows`
  - `rdx-cli`, RAP, Transaction Manifest V2, standalone Subintent, x402-style payment, signed partial transaction, notarization, submission, and status workflow guidance
- `radix-mcp-servers`
  - Radix MCP server selection and configuration guidance

## Included MCP Servers

- `astrolescent`
- `sbor-ez-mode`

## Bundle Layout

- `.codex-plugin/plugin.json`
- `.mcp.json`
- `skills/`
- `assets/`

## Installation

This folder already uses the Codex plugin bundle structure. Install it from this GitHub repository in Codex, then enable the `Radix` plugin.

For local development, clone this repository and use the repository root as the plugin bundle source.

```bash
git clone https://github.com/Kafkafrate/Radix-DLT-Codex-Plugin.git
```

## Runtime Notes

- The bundled MCP servers run via `npx`, so first use may download packages.
- The deep protocol references live under `skills/radix-context/references/`.
- The agent workflow references live under `skills/radix-agent-workflows/references/`.

## Attribution

This plugin was assembled by Vlad (@kafkafrate) from public Radix ecosystem resources and skills by @xStelea. See the copied references inside each skill for source context.
