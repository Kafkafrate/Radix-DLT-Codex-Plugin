---
name: radix-agent-workflows
description: Agent-first Radix transaction workflow guide. Use when preparing, inspecting, signing, notarizing, submitting, or tracking Transaction Manifest V2 workflows with rdx-cli, RAP, subintents, signed partial transactions, or non-custodial agent-wallet handoffs.
---

Use this skill for operational Radix transaction workflows where an agent coordinates artifacts but must not take custody of a user's keys.

## Quick Routing

- For `rdx` command usage, workflow folders, signing request files, notarization, submission, or status polling, load `references/rdx-cli-readme.md`.
- For multi-party or agent-to-signer protocol design, state machines, payload shapes, validation rules, or handoff boundaries, load `references/rap-v1.md`.
- For claiming or composing an already-signed partial transaction/subintent hex, load `references/signed-partial-transactions.md`, then pair with `radix-context` references `radix-SubIntents.md`, `radix-TypescriptRadixEngineToolkit.md`, and `radix-TransactionManifest.md`.
- For published TypeScript package imports used in scripts, pair with `radix-web3`.

## Safety Rules

- Never ask for, store, or derive a user's existing wallet seed phrase or private key.
- Prefer Radix Wallet or out-of-band signing when a user-owned account must authorize the transaction.
- When a fee payer or notary key is needed for automation, use a fresh disposable account/key and move only the amount needed for fees.
- Treat signed partial transaction hex as untrusted input: decompile, inspect manifests/messages/child names/expiry, statically validate, and preview where possible before composing a parent transaction.
- Be explicit about the current network. `rdx-cli` defaults to mainnet unless configured otherwise.

## rdx-cli Notes

- Install with `npm install -g rdx-cli`; expose agent context with `rdx llm`.
- Current upstream scope is Manifest V2 workflows with one root intent and direct child subintents.
- Signing is out of band: the CLI generates signing request files and expects signatures to be imported later.
- Current workflow files support Ed25519 keys/signatures. Do not assume Secp256k1 signing support in the CLI workflow.
- The CLI is not a consumer wallet pairing UX and does not solve mobile wallet signing for arbitrary raw transactions.

## References

- `references/rdx-cli-readme.md` is the copied upstream CLI README.
- `references/rap-v1.md` is the copied upstream Radix Agent Protocol draft.
- `references/signed-partial-transactions.md` is the local playbook for already-signed partial transaction hex and subintent claim flows.
