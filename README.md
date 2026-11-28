# Marque

Sign a JSON message. Verify which address signed it.

Marque proves that the sender holds a key and that the message is unchanged. Your application decides who an address belongs to, whether to trust it and what it may do. The core exports two functions, `sign` and `verify`, and has two runtime dependencies, `@noble/curves` and `@noble/hashes`.

## One-minute quickstart

Run these commands in this checkout:

```sh
npm ci
npm run example
```

The [round-trip example](https://github.com/jackmorganxyz/marque/blob/main/examples/round-trip.mjs) creates a temporary key and verifies a message. Then it rejects a tampered copy and a replay. It never prints the private key.

```text
✓ Message verified from 0x…
✓ Tampered message rejected
✓ Replayed message rejected
```

## Install

Marque needs Node.js 18 or later and ESM.

```sh
npm install @jackmorgan/marque
```

The unscoped `marque` package is an unrelated project.

## Use

```ts
import { sign, verify } from '@jackmorgan/marque';

const message = await sign({ task: 'summarize', text: 'Hello' }, {
  privateKey,        // Dedicated secp256k1 key from your secret store.
  aud: 'bob-inbox',  // Recipient ID that both applications agree on.
});

// Deliver JSON.stringify(message) through your existing transport.
const result = await verify(message, { aud: 'bob-inbox', consumeNonce });
if (result.ok && trustedAddresses.has(result.signer.toLowerCase())) {
  // Apply your action permissions, then use message.payload.
}
```

Your application supplies `privateKey`, `consumeNonce` and `trustedAddresses`. `consumeNonce(key, expiresAt)` must record an unused key atomically until its expiry in Unix seconds, and return `true` only once. All receiver instances must share that storage. The callback may return a promise. A storage error fails verification. The [integration guide](https://github.com/jackmorganxyz/marque/blob/main/docs/integration.md) covers setup and failure handling.

For a receiver with key setup, an address allowlist and shared replay storage, use the [Redis recipe](https://github.com/jackmorganxyz/marque/blob/main/docs/integration.md#run-the-redis-recipe).

## API

| Operation | Arguments | Result |
| --- | --- | --- |
| `sign(payload, { privateKey, aud, ttl? })` | Plain JSON, a `0x`-prefixed 32-byte secp256k1 key, the recipient ID, and a lifetime in whole seconds from 1 to 300. The lifetime defaults to 300. | `Promise<Signed>`. Throws on invalid input. |
| `verify(message, { aud, consumeNonce, now? })` | The untrusted message, the expected recipient ID, the atomic nonce callback, and an optional clock override in Unix seconds. | `Promise<{ ok: true, signer } \| { ok: false, reason }>`. Never throws. Every failed check returns `ok: false`. |

TypeScript exports `Hex`, `Address`, `Signed`, `VerifyFailure` and `VerifyResult`. Narrow on `result.ok`. Failure reasons are a typed union. `nonce store failed` means the callback threw or returned a value that is not a boolean. `replay` means it returned `false`. The [failure guide](https://github.com/jackmorganxyz/marque/blob/main/docs/integration.md#handle-failures) lists every reason and what to do next.

Returned addresses use EIP-55 checksum casing, so compare them case-insensitively. `aud` is a non-empty, case-sensitive ID. Pass the receiver's configured ID, not the value from an incoming message.

## Message format

The v2 envelope has eight fields: `v`, `signer`, `aud`, `ts`, `exp`, `nonce`, `payload` and `sig`. A random 12-byte nonce identifies each message. The EIP-191 signature covers `"marque/v2\n"` followed by the canonical JSON of every field except `sig`. Canonical JSON sorts object keys at every level, keeps array order and writes everything else as compact JSON. Marque signs the payload as is and rejects extra envelope fields.

`verify` checks the structure, the recipient ID, the expiry, a five-minute window for lifetime and clock skew, and the recovered signer. Then it consumes the nonce. It makes no network requests. v2 does not support v1 envelopes or the domain-based APIs.

## Security boundaries

- A signature does not prove a person's identity, their approval or that the content is safe. Apply your own address trust and action permissions.
- Keep dedicated keys out of prompts, logs and public bundles. Your application owns enrollment, rotation and revocation.
- Signatures do not encrypt messages. Use a secure transport.
- Use plain JSON. Marque rejects `undefined`, bigints, functions, symbols, sparse arrays, custom objects, cycles, non-finite numbers and unsafe integers. Set your own limits on input size and depth. Marque does not implement the full RFC 8785 canonicalization.
- Replay protection depends on shared, durable, atomic storage and on synchronized clocks. `verify` consumes the nonce before it returns success, so use application idempotency for retries.

## Guides

- [Integrate with an agent or service](https://github.com/jackmorganxyz/marque/blob/main/docs/integration.md)
- [Instructions for coding agents](https://github.com/jackmorganxyz/marque/blob/main/docs/agent.md)
- [Developer page and browser playground](https://github.com/jackmorganxyz/marque/blob/main/site/README.md)
- [Use cases](https://github.com/jackmorganxyz/marque/blob/main/docs/USE_CASES.md)
- [Agent login](https://github.com/jackmorganxyz/marque/blob/main/docs/authentication.md)
- [Contribute and release](https://github.com/jackmorganxyz/marque/blob/main/CONTRIBUTING.md)

Runtime notes cover [eve](https://github.com/jackmorganxyz/marque/blob/main/docs/eve.md), [Flue](https://github.com/jackmorganxyz/marque/blob/main/docs/flue.md), [OpenClaw](https://github.com/jackmorganxyz/marque/blob/main/docs/openclaw.md) and [managed agents](https://github.com/jackmorganxyz/marque/blob/main/docs/managed-agents.md). Each note points to the v2 integration guide and links to its v1 guide.

Run `npm run check` before you contribute. To report a vulnerability, see [SECURITY.md](SECURITY.md). Marque uses the [MIT license](LICENSE).
