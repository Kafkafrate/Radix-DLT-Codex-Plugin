# Radix x402 Payment Flow Playbook

Use this for Radix x402-style protected resource payments where an agent pays for an HTTP resource by preparing and signing a Radix Subintent.

## Roles

- Payer: owns the account and signs the payment Subintent.
- Facilitator: validates the signed partial transaction, wraps it in a root transaction, pays network fees, submits, and observes settlement.
- Merchant/pay-to account: receives the protected-resource payment.
- Protected resource: the HTTP route served only after settlement.

## Payer-Side Flow

1. Request the protected resource.
2. Read the `402` payment requirements.
3. Build the payment Subintent from structured requirements, not from arbitrary server-authored RTM.
4. Prepare the Subintent:

```bash
rdx subintent prepare \
  --manifest ./payment-subintent.rtm \
  --header ./subintent-header.json \
  --root-manifest ./preview-root.rtm
```

5. Sign only the generated Subintent hash out of band.
6. Build the signed partial transaction:

```bash
rdx subintent build \
  --prepared ./prepared-subintent.json \
  --signature ./signature-file.json
```

7. Retry the HTTP request with the signed partial transaction as the payment payload.

Use `--no-preview` only when a preview root cannot be built and the user explicitly accepts skipping preview.

## Facilitator-Side Flow

1. Parse the payment payload.
2. Decode the signed partial transaction.
3. Derive the Subintent hash, payer details, expiry, manifest shape, asset, amount, and signatures from the signed payload.
4. Validate exact payment semantics against the structured requirements.
5. Preview the wrapped root transaction where possible.
6. Submit the sponsored root transaction.
7. Poll until `CommittedSuccess`.
8. Serve the protected resource or record settlement for safe retry handling.

## Guardrails

- Do not release content after `Submitted`; require `CommittedSuccess`.
- Do not trust client-provided payer account, Subintent hash, or expiry metadata. Derive it from the signed partial transaction.
- Do not ask the payer to sign facilitator-authored payment RTM as the normal path.
- Advisory payment manifest templates are for rendering and debugging only.
- Advisory preview root templates are for best-effort preview only.
- Keep facilitator notary, fee payer, and pay-to account roles distinct.

## Upstream Reference

- Example implementation: `https://github.com/xstelea/radix-web3.js/tree/main/examples/x402`
- Protected resource announced with `rdx-cli@0.2.0`: `https://x402-radix-reference.xstelea.workers.dev/protected/reference.md`
