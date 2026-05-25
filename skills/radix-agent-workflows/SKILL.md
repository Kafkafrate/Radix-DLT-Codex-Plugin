---
name: radix-agent-workflows
description: Agent-first Radix transaction workflow guide. Use when preparing, inspecting, signing, notarizing, submitting, or tracking Transaction Manifest V2 workflows with rdx-cli, RAP, standalone subintents, signed partial transactions, x402-style Radix payment flows, or non-custodial agent-wallet handoffs.
---

Use this skill for operational Radix transaction workflows where an agent coordinates artifacts but must not take custody of a user's keys.

## Quick Routing

- For `rdx` command usage, workflow folders, signing request files, notarization, submission, or status polling, load `references/rdx-cli-readme.md` and `references/rdx-cli-context.md`.
- For standalone Subintent commands, load `references/rdx-cli-context.md`; the important command surface is `rdx subintent prepare` followed by `rdx subintent build`.
- For Radix x402-style payment flows, protected resources, payer Subintent construction, facilitator settlement, payment middleware, or sponsored payment design, load `references/x402-payment-flow-playbook.md`, then `references/x402-radix-reference-design.md` if more detail is needed.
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

- Install the current v2 CLI with `npm install -g rdx-cli@0.2.0`; expose agent context with `rdx llm`.
- Current upstream scope is Manifest V2 workflows with one root intent and direct child subintents, plus standalone root Subintent preparation/build workflows.
- Signing is out of band: the CLI generates signing request files and expects signatures to be imported later.
- Current workflow files support Ed25519 keys/signatures. Do not assume Secp256k1 signing support in the CLI workflow.
- The CLI is not a consumer wallet pairing UX and does not solve mobile wallet signing for arbitrary raw transactions.

## Standalone Subintent Notes

- Use `rdx subintent prepare --manifest <subintent.rtm> --header <subintent-header.json> --root-manifest <preview-root.rtm>` when a payer needs to sign a standalone Subintent.
- Use `rdx subintent prepare ... --no-preview` only when preview is explicitly impossible or unsuitable.
- A preview root manifest must contain exactly one `<subintentHash>` placeholder; `rdx` replaces it with the computed Subintent hash for best-effort preview.
- Use `rdx subintent build --prepared <prepared-subintent.json> --signature <signature-file.json>` to produce the signed partial transaction hex.
- Standalone Subintent workflows are generic; do not invent x402-specific CLI commands.

## Radix x402 Notes

- Treat x402 on Radix as a sponsored payment pattern: the payer signs a payment Subintent, and a facilitator wraps it in a root transaction, pays network fees, submits, and observes settlement.
- The protected-resource retry payload should contain the signed partial transaction as the authoritative payment payload. Derive payer details, Subintent hash, expiry, and payment metadata from the signed payload during validation.
- Build the payment Subintent from structured payment requirements. Do not ask the payer to blindly sign server-authored RTM.
- Use advisory payment manifest templates only for rendering/debugging, and advisory preview root manifests only for best-effort preview.
- Do not serve the protected resource after mere submission. The release boundary is Gateway `CommittedSuccess`.
- The reference protected resource announced upstream is `https://x402-radix-reference.xstelea.workers.dev/protected/reference.md`.

## References

- `references/rdx-cli-readme.md` is the copied upstream CLI README.
- `references/rdx-cli-context.md` is the copied upstream CLI context with standalone Subintent workflow details.
- `references/rap-v1.md` is the copied upstream Radix Agent Protocol draft.
- `references/x402-payment-flow-playbook.md` is the local operational playbook for Radix x402-style payment flows.
- `references/x402-radix-reference-design.md` is the copied upstream x402 Radix reference design.
- `references/signed-partial-transactions.md` is the local playbook for already-signed partial transaction hex and subintent claim flows.
