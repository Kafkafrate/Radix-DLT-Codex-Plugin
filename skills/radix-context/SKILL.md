---
name: radix-context
description: Deep reference docs for Radix DLT, Scrypto, Effect, TanStack Router, and surrounding transaction tooling. Use when implementing, debugging, or reviewing Radix dApps, transaction manifests, subintents, Gateway queries, SBOR encoding, ROLA auth, Effect-based service layers, or Scrypto and offline transaction workflows.
---

Use `references/index.md` as the routing table.

Load only the documents needed for the current task. This skill is intentionally reference-heavy.

## Quick Routing

- For a Radix dApp in TypeScript, start with `references/radix-radix-dapp-toolkit.md`, `references/radix-TransactionManifest.md`, `references/radix-TypescriptRadixEngineToolkit.md`, and `references/radix-Gateway.md`.
- For wallet login or ROLA verification, load `references/radix-radix-dapp-toolkit.md`, `references/radix-ROLA.md`, `references/radix-Account.md`, and `references/radix-Gateway.md`.
- For transaction building, manifest review, signing, or subintents, load `references/radix-Sbor.md`, `references/radix-TransactionManifest.md`, `references/radix-SubIntents.md`, `references/radix-transactions.md`, then `references/radix-TxTool.md` or `references/radix-TypescriptRadixEngineToolkit.md` depending on runtime.
- For signed partial transaction hex, giveaway/claim child intents, or non-custodial agent transaction handoffs, pair this skill with `radix-agent-workflows`.
- For Scrypto and on-ledger primitives, load `references/radix-Sbor.md`, `references/radix-AccessRule.md`, `references/radix-Account.md`, and `references/radix-RadixEngineToolkit.md`.
- For Gateway or ledger-state work, load `references/radix-Gateway.md` for TypeScript or `references/radix-GatewayRustSdk.md` for Rust.
- For Effect service design, load `references/effect-Pipe.md`, `references/effect-Context.md`, `references/effect-Layer.md`, and `references/effect-Schema.md` before changing service wiring.
- For TanStack Start or consultation dApp patterns, load `references/tanstack-Router.md` and `references/tanstackStart-ConsultationDapp.md`.

## Working Rules

- Prefer the routed reference docs over memory for manifest syntax, SBOR shapes, Gateway behavior, and protocol rules.
- Read `references/source-readme.md` only for repo-level orientation. Use `references/index.md` for task-based routing.
- When the task is specifically about published TypeScript package APIs from `radix-web3.js`, pair this skill with `radix-web3`. Use this skill for protocol semantics and ledger rules.
- When the task is specifically about `rdx-cli`, RAP, signing handoff artifacts, or signed partial transaction composition, pair this skill with `radix-agent-workflows`.
- When the task is about selecting or installing Radix ecosystem MCP servers, pair this skill with `radix-mcp-servers`.
- If a task only needs one protocol slice, do not bulk-load the full reference set.

## References

- `references/index.md` is the primary router and dependency map.
- `references/source-readme.md` is the upstream repo overview from `xstelea/radix-context`.
