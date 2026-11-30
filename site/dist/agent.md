# Build with Marque core v2.0.0

Install core v2 with `npm install @jackmorgan/marque`. It needs Node.js 18 or later and ESM. The only runtime exports are `sign` and `verify`.

## API

- `await sign(payload, { privateKey, aud, ttl? })` returns a v2 `Signed` envelope. Pass plain JSON, a dedicated `0x`-prefixed 32-byte secp256k1 key and a non-empty recipient ID. The lifetime is a whole number of seconds from 1 to 300, and the default is 300. Invalid input throws.
- `await verify(message, { aud, consumeNonce, now? })` returns `{ ok: true, signer }` or `{ ok: false, reason }`. Pass the receiver's configured recipient ID, never a value from the incoming message. `now` is in Unix seconds. Leave it unset outside tests.
- `consumeNonce(key, expiresAt)` must keep a new key atomically until its expiry in Unix seconds. All receivers must share this storage, and it must survive restarts. Return exactly `true` the first time and `false` for every repeat. Throw on a storage error. `verify` returns `nonce store failed` when the callback throws or returns a value that is not a boolean.
- Types: `Hex`, `Address`, `Signed`, `VerifyFailure` and `VerifyResult`. The failure reasons are `invalid verification context`, `malformed envelope`, `bad version`, `wrong audience`, `expired`, `clock skew`, `signer mismatch`, `replay`, `nonce store failed` and `verification failed`.

## Application responsibilities

Keep keys out of prompts, logs and public bundles. Enroll public addresses through a trusted channel. Compare addresses in lowercase. A signature proves control of a key. It does not prove identity, permission or safe content. Never enroll the sender of an incoming message automatically.

Limit request size and JSON depth before verification. After verification, check the address allowlist, the action permissions and the payload schema. Deliver the complete envelope over a secure transport. Marque needs no domain setup, identity service or blockchain.

`verify` consumes the nonce before your handler runs. For retries, put an operation ID in the signed payload and keep durable idempotency records in your application. A fresh signature does not prove that an operation is new. If storage fails, reject the message. Never fall back to accepting messages or to an in-memory cache.

The runnable Redis recipe is `examples/redis-receiver.mjs`, and `docs/integration.md` explains its setup. Keep each Redis record until it expires, through restarts, memory pressure and failover. Use `examples/keygen.mjs` to set up a local key. These files are examples. They are not part of the core API.

## Check your integration

In the Marque checkout, run `npm ci` and `npm run check`. If Redis is running, set `REDIS_URL` and run `npm run test:redis`. Test valid messages, tampering, unknown senders, a wrong recipient ID, expiry, unavailable storage, concurrent replays and receiver restarts. Only one verification of an envelope may succeed. Do not call an integration ready for production because the browser demo works.

## Complete local example

Run `npm run example` in this checkout. The full source is [examples/round-trip.mjs](../examples/round-trip.mjs). If Marque is installed, save the source as `quickstart.mjs` and run `node quickstart.mjs`. Its key and replay cache exist only while it runs. The copy button on the website copies the full file.

```js
import assert from 'node:assert/strict';
import { createECDH } from 'node:crypto';
import { sign, verify } from '@jackmorgan/marque';

// Ephemeral demo key. Production keys belong in your application's secret store.
const key = createECDH('secp256k1');
key.generateKeys();
const privateKey = `0x${key.getPrivateKey('hex').padStart(64, '0')}`;
const message = await sign({ task: 'summarize', text: 'Hello' }, {
  privateKey, aud: 'bob-inbox',
});

// This demo trusts the key it created above. Never enroll keys from incoming messages.
const trustedAddresses = new Set([message.signer.toLowerCase()]);
// shortcut: process-local replay storage. Replace it with an atomic durable store before deployment.
const seen = new Map();
const consumeNonce = (key, expiresAt) => {
  const now = Math.floor(Date.now() / 1000);
  for (const [k, expiry] of seen) if (expiry <= now) seen.delete(k);
  if (seen.has(key)) return false;
  seen.set(key, expiresAt);
  return true;
};

const received = JSON.parse(JSON.stringify(message));
const context = { aud: 'bob-inbox', consumeNonce };
const result = await verify(received, context);
assert.equal(result.ok, true);
assert.equal(trustedAddresses.has(result.signer.toLowerCase()), true);
console.log('✓ Message verified from', result.signer);
assert.equal((await verify({ ...received, payload: 'tampered' }, context)).ok, false);
console.log('✓ Tampered message rejected');
assert.equal((await verify(received, context)).reason, 'replay');
console.log('✓ Replayed message rejected');
```
