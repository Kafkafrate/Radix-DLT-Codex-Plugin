# Signed Partial Transaction Playbook

Use this when a user provides a signed partial transaction/subintent hex and wants an agent to compose, notarize, submit, or inspect the parent transaction.

## Core Principles

- A signed partial transaction is already authorized by another signer. Do not modify its manifest or signature payload unless you can explain and verify the byte-level correction.
- A parent transaction must reference the child by the same named intent expected by the root manifest, then yield to that child.
- The parent still needs its own fee payer, notary, and signatures.
- Prefer a new disposable fee account funded only with fee XRD when automation requires local signing.
- Move resulting assets to the user's real wallet account in the same parent transaction when the child flow permits it, or sweep them afterward with a normal transfer.

## Inspection Checklist

1. Decompile the signed partial transaction with `@steleaio/radix-engine-toolkit` or the Radix Engine Toolkit APIs.
2. Record the subintent hash/id, expiry, message, blobs, child subintents, and manifest instructions.
3. Verify method names, named bucket/proof usage, and resource/account/component addresses.
4. Statically validate the signed partial transaction.
5. If the manifest is a giveaway or claim, confirm the destination account in the parent transaction is the user's intended account.
6. Preview when possible before notarization/submission.

## Composition Pattern

For a direct child claim, the parent manifest usually follows this shape:

```rtm
CALL_METHOD
    Address("<fee_account>")
    "lock_fee"
    Decimal("<fee_amount>")
;
USE_CHILD
    NamedIntent("claim")
;
YIELD_TO_CHILD
    NamedIntent("claim")
;
CALL_METHOD
    Address("<user_destination_account>")
    "try_deposit_batch_or_abort"
    Expression("ENTIRE_WORKTOP")
    Enum<0u8>()
;
```

The exact named intent must match how the transaction builder attaches the signed child.

## TypeScript Toolkit Pattern

Use `@steleaio/radix-engine-toolkit` when the workflow needs low-level Transaction Manifest V2 or signed partial transaction support.

Typical operations:

- `RadixEngineToolkit.SignedPartialTransactionV2.decompile(...)`
- `RadixEngineToolkit.SignedPartialTransactionV2.staticallyValidate(...)`
- `TransactionV2Builder.addSignedSubintent(...)`
- `PrivateKey.Ed25519(...)` or `PrivateKey.Secp256k1(...)` for disposable fee/notary keys
- `RadixEngineToolkit.NotarizedTransactionV2.compile(...)`
- Gateway `/transaction/submit` and status polling

## rdx-cli Boundary

`rdx-cli` is best when the agent controls the workflow from source manifests and JSON artifacts. It prepares, inspects, creates signing requests, imports signatures, notarizes, submits, and tracks Manifest V2 transactions.

For an already-signed partial transaction hex from a third party, use the toolkit playbook above unless the CLI has explicit support for importing that exact artifact shape.

## Security Review

- Do not reuse a user's main seed in a local script.
- Do not publish private keys or workflow files containing signatures unless the user explicitly intends that.
- Confirm account addresses and resource addresses before submission.
- After using a disposable fee account, sweep remaining XRD back to the user's chosen account if economically sensible.
