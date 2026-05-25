---
name: radix-web3
description: Guide for the `radix-web3.js` ecosystem. Use when implementing or debugging Radix integrations in JavaScript or TypeScript, including rdx-cli package usage, x402-style payment flows, transaction submission, address derivation, wallet connection, Gateway queries, Effect-based transaction streaming, tx-tool helpers, SBOR helper usage, RAP, or agent-wallet wiring around the Radix SDK packages.
---

Use `references/package-map.md` first. It maps user intent to the right package, npm name, source directory, and reference file.

## Package Routing

- For end-to-end client setup, keypairs, account derivation, or manifest helpers, load `references/source-readme.md` and `references/core-readme.md`.
- For `rdx-cli`, RAP, Transaction Manifest V2 workflow files, standalone Subintent commands, signing request handoffs, notarization, submission, or status tracking, load `references/cli-readme.md`, `references/cli-context.md`, and `references/rap-v1.md`, then pair with `radix-agent-workflows`.
- For x402-style Radix payment implementations, protected resources, facilitators, payment middleware, or sponsored Subintent settlement, load `references/x402-radix-reference-design.md`, then pair with `radix-agent-workflows`.
- For wallet connection, Radix Connect relay, deeplinks, or QR-style handoff flows, load `references/connect-readme.md`.
- For Effect-based Gateway work, tagged errors, balance helpers, entity lookups, ROLA helpers, or KVS access, load `references/gateway-readme.md` and `references/package-map.md`.
- For streaming confirmed transactions, load `references/transaction-stream-readme.md`.
- For GOAT or agent-wallet wiring, load `references/agent-toolkit-readme.md`.
- For already-signed partial transaction hex, child subintents, or claim/giveaway composition flows, pair with `radix-agent-workflows` and `radix-context`.
- `@radix-effects/tx-tool`, `@steleaio/radix-engine-toolkit`, and `sbor-ez-mode` are lightly documented upstream. Use `references/package-map.md` for their purpose and exported entrypoints, then pair with `radix-context` for protocol-level behavior.

## Working Rules

- Treat this skill as the package and API guide for the monorepo.
- When protocol rules, manifest semantics, SBOR details, or ledger behavior are unclear, switch to `radix-context`.
- When workflow safety, non-custodial signing boundaries, signed partial transactions, or `rdx-cli` artifact state machines matter, switch to `radix-agent-workflows`.
- Prefer the npm package names and source directories in `references/package-map.md` when adding dependencies or imports.
- If you are working inside the upstream monorepo itself, assume Node `>=20`, `pnpm@10`, and Turbo tasks from the root package.
- The `agent-toolkit` README text does not fully match the package metadata. Treat `references/package-map.md` as the authoritative map for package names and current exports in this repo.

## References

- `references/package-map.md` is the primary package selector and source-derived summary.
- The copied upstream READMEs and RAP draft are stored alongside it for package-specific details.
