# Radix Web3.js Package Map

This file is a generated summary based on the current `xstelea/radix-web3.js` monorepo README files, package metadata, and exported entrypoints.

## Monorepo Baseline

- Runtime: Node `>=20`
- Package manager: `pnpm@10`
- Task runner: Turbo
- Root scripts: `build`, `dev`, `test`, `publish-packages`, `format`, `lint`, `check-types`

## Pick A Package By Task

| Task | Package | Source Dir | Primary References |
| --- | --- | --- | --- |
| Agent-first transaction workflows, Manifest V2 preparation, standalone Subintent preparation/build, signing requests, notarization, submission, status polling | `rdx-cli` | `packages/cli` | `cli-readme.md`, `cli-context.md`, `rap-v1.md`, `radix-agent-workflows` |
| x402-style protected resource payments, payer-signed Subintents, sponsored facilitator settlement | example package | `examples/x402` | `x402-radix-reference-design.md`, `radix-agent-workflows` |
| General Radix client setup, account derivation, keypairs, manifest helpers | `radix-web3.js` | `packages/core` | `source-readme.md`, `core-readme.md` |
| Wallet connection, relay transport, deep links, request/response flow | `radix-connect` | `packages/connect` | `connect-readme.md` |
| Effect-based Gateway access, ROLA helpers, entity and balance queries | `@radix-effects/gateway` | `packages/gateway` | `gateway-readme.md` |
| Streaming transactions with Effect | `@radix-effects/transaction-stream` | `packages/transaction-stream` | `transaction-stream-readme.md` |
| Transaction lifecycle helpers, Manifest V1/V2 utilities, signer abstractions, static analysis | `@radix-effects/tx-tool` | `packages/tx-tool` | this file plus `radix-context` transaction references |
| Low-level signed partial transaction/subintent composition | `@steleaio/radix-engine-toolkit` | dependency used by `packages/cli`, `packages/core`, `packages/tx-tool` | `radix-agent-workflows`, `radix-context` |
| GOAT or agent-wallet wiring around Radix | `radix-agent-toolkit` | `packages/agent-toolkit` | `agent-toolkit-readme.md`, this file |
| SBOR helper library used by the ecosystem packages | `sbor-ez-mode` | `packages/sbor-ez-mode` | this file |
| Shared internal helpers | `@radix-effects/shared` | `packages/shared` | source only, not a primary entrypoint |

## Current Package Metadata

| Package | Version | Notes |
| --- | ---: | --- |
| `rdx-cli` | `0.2.0` | CLI binary `rdx`; adds standalone Subintent prepare/build commands for signed partial transaction workflows and Radix x402-style payment flows. |
| `radix-web3.js` | `0.6.0` | Core client package. |
| `radix-connect` | `0.3.0` | Relay/deeplink transport and wallet connection helpers. |
| `@radix-effects/gateway` | `0.6.0` | Effect Gateway API layer. |
| `@radix-effects/transaction-stream` | `0.1.7` | Effect stream for confirmed transaction ingestion. |
| `@radix-effects/tx-tool` | `0.2.0` | Transaction, manifest, and signed partial transaction inspection helper package. |
| `radix-agent-toolkit` | `0.1.8` | GOAT plugin/toolkit package. |
| `sbor-ez-mode` | `0.2.0` | SBOR schema/value helper package. |
| `@radix-effects/shared` | `0.0.1` | Shared internals. |

## Package Notes

### `rdx-cli`

- Purpose: agent-first CLI for Radix Transaction Manifest V2 workflows, including standalone Subintent workflows.
- Install with `npm install -g rdx-cli@0.2.0`; ask the CLI for agent context with `rdx llm`.
- Handles preparation, inspection, signing request generation, signature import, notarization, submission, and status observation.
- Current upstream scope: one root transaction intent, direct child subintents, standalone root Subintent preparation/build, Manifest V2, Ed25519 workflow signing files, and out-of-band signing.
- It does not store private keys, pair to consumer wallets, or provide a high-level mobile wallet UX.
- Standalone Subintent flow:
  - `rdx subintent prepare --manifest <subintent.rtm> --header <subintent-header.json> --root-manifest <preview-root.rtm>`
  - or `rdx subintent prepare ... --no-preview` when preview is explicitly skipped
  - `rdx subintent build --prepared <prepared-subintent.json> --signature <signature-file.json>`
  - output includes signed partial transaction hex for facilitators or parent workflows.
- A preview root manifest must contain exactly one `<subintentHash>` placeholder.
- Source exports from `packages/cli/src/index.ts` include:
  - `accountReads`
  - `artifacts`
  - `addSignatures`
  - `config`
  - `json`
  - `llm`
  - `notarize`
  - `prepare`
  - `schemas`
  - `signatureImport`
  - `signingRequests`
  - `status`
  - `submit`
  - `subintent`
  - `subintentAssembly`
  - `templates`

### x402 Radix Reference

- Source: `examples/x402`.
- Purpose: demonstrate protected HTTP resources paid with Radix Transaction Manifest V2 sponsored payment flows.
- The payer constructs and signs a payment Subintent from structured payment requirements.
- The facilitator validates the signed partial transaction, wraps it in a root transaction, pays fees, submits, and waits for settlement.
- The authoritative retry payload is the signed partial transaction. Do not trust payer metadata supplied separately in HTTP JSON.
- The protected resource should be released only after Gateway `CommittedSuccess`, not merely after transaction submission.
- The upstream reference resource is `https://x402-radix-reference.xstelea.workers.dev/protected/reference.md`.

### RAP V1

- RAP is a draft agent protocol for coordinating Radix transaction workflows without key custody.
- The state machine is: `DraftInputs` -> `Prepared` -> `IntentSigning` -> `IntentSignaturesComplete` -> `NotaryRequested` -> `NotarySigning` -> `NotarySignatureComplete` -> `Submitted`, with `Observed` as a status overlay.
- Draft inputs use inline RTM for the root manifest and each direct child subintent.
- A root manifest that yields to a child must use `YIELD_TO_CHILD NamedIntent("<subintentId>")`, and every yielded child must be present in the subintent set.

### `radix-web3.js`

- Top-level example flow:
  - create an Ed25519 keypair
  - create a `RadixWeb3Client`
  - derive an account address from the public key
  - build a manifest with `sendResourceManifest`
  - submit the transaction
  - query balances
- `packages/core/src/index.ts` exports:
  - `account`
  - `client`
  - `keypairs`
  - `manifests`
  - `network`
  - `transaction`

### `radix-connect`

- Purpose: wallet connection library using the Radix Connect relay.
- Key upstream entrypoints:
  - `createRadixConnectClient`
  - `createRadixConnectRelayTransport`
- Source export groups include:
  - `client`
  - `crypto`
  - `schemas`
  - `transports`
  - `types`
  - `rola/createRolaMessage`
- The crypto helpers include `mnemonicToPrivateKey`; use this only for new disposable/dev wallets or explicit local test flows, not for a user's existing wallet seed.

### `@radix-effects/gateway`

- Purpose: Effect wrapper around the Radix Gateway API.
- The upstream README positions it as a typed Effect layer for both Node and browser runtimes.
- Export surface from `packages/gateway/src/index.ts` includes:
  - `gatewayApiClient`
  - `getAddressByNonFungible`
  - `getComponentState`
  - `getFungibleBalance`
  - `getKeyValueStore`
  - `getLedgerState`
  - `getNftResourceManagers`
  - `getNonFungibleBalance`
  - `getNonFungibleLocation`
  - `getResourceHolders`
  - `keyValueStoreData`
  - `keyValueStoreKeys`
  - `previewTransaction`
  - `rola`
  - `sbor`
  - multiple `state/*` helpers

### `@radix-effects/transaction-stream`

- Purpose: stream transactions from the Radix network using Effect.
- Main mental model:
  - obtain `TransactionStreamService`
  - configure `ConfigService`
  - consume batches from the Effect `Stream`
- Best when you need long-running ingestion, indexing, or monitoring.

### `@radix-effects/tx-tool`

- There is no dedicated upstream README in the repo.
- `packages/tx-tool/src/index.ts` exports:
  - `manifests`
  - `signer`
  - `test-helpers`
  - `compileTransaction`
  - `createTransactionIntent`
  - `createTransactionIntentV2`
  - `epoch`
  - `intentHash`
  - `inspectSignedPartialTransaction`
  - `notaryKeyPair`
  - `previewTransaction`
  - `staticallyAnalyzeManifest`
  - `staticallyAnalyzeManifestV2`
  - `staticallyValidateManifest`
  - `submitTransaction`
  - `transactionHeader`
  - `transactionHeaderV2`
  - `transactionHelper`
  - `transactionStatus`
  - `schemas`
- Source filenames suggest built-in manifest helpers for:
  - `addFeePayer`
  - `faucet`
  - `createBadge`
  - `createFungibleToken`

### `@steleaio/radix-engine-toolkit`

- This is the low-level toolkit dependency currently used by the CLI, core, gateway, and tx-tool packages.
- Use it directly when you need Transaction Manifest V2 builder APIs, signed partial transaction decompilation/validation, subintent composition, or notarized transaction compilation that the higher-level packages do not expose yet.
- Pair with `radix-agent-workflows` for safety and workflow guidance.

### `radix-agent-toolkit`

- Package metadata names the package `radix-agent-toolkit`.
- The copied upstream README currently calls the example "Goat Wallet Radix" and shows `@goat-sdk/wallet-radix` style usage.
- Treat the local package metadata as authoritative for this monorepo, and treat the README snippet as conceptual guidance.
- Source plugin exports currently include `core` and `astrolecent` from `packages/agent-toolkit/src/plugins/index.ts`; preserve the upstream spelling when importing from source.

### `sbor-ez-mode`

- Purpose: SBOR-focused helper package used by the ecosystem packages.
- `packages/sbor-ez-mode/src/index.ts` exports:
  - `SborSchema`
  - `SborError`
  - `StructSchema`
  - `OrderedTupleSchema`
  - `EnumSchema`
  - `MapSchema`
- The package also appears in `awesome-radix-mcp-servers` as the basis for a separate MCP server that generates package schemas.

## Cross-Skill Guidance

- Use `radix-agent-workflows` for rdx-cli, RAP, standalone Subintent workflows, x402-style payment flows, signed partial transactions, subintent claim flows, notarization, submission, and non-custodial agent signing handoffs.
- Use `radix-web3` for package choice, entrypoints, and code-level SDK guidance.
- Use `radix-context` for manifest semantics, SBOR details, Gateway behavior, Scrypto, and other protocol rules.
