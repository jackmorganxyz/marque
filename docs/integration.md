# Integrate with an agent or service

Marque needs a signing key and a recipient ID that both sides agree on. Your application owns delivery, trusted addresses, permissions and replay storage. Start with the [round-trip example](../examples/round-trip.mjs). The recipe below adds a shared Redis store.

## Run the Redis recipe

Run these commands from this checkout, with Redis 7 or later running locally:

```sh
npm ci
node examples/keygen.mjs
set -a
. ./.env.local
set +a
export MARQUE_AUDIENCE=bob-inbox
export REDIS_URL=redis://127.0.0.1:6379
node examples/send.mjs | node examples/redis-receiver.mjs
```

The [key setup script](../examples/keygen.mjs) creates `.env.local` with mode `0600` and prints only the public address. It refuses to overwrite an existing file. Keep `.env*` files out of Git. This local walkthrough enrolls the key that the script created. In production, keep the private key in the sender's secret store. Configure the receiver separately with the approved public addresses. The receiver never needs the private key.

The [sender](../examples/send.mjs) signs a `summarize` request with a unique operation ID. The [receiver](../examples/redis-receiver.mjs) reads JSON from stdin and rejects input over 16 KiB or deeper than 32 levels. Then it verifies the envelope, checks the address allowlist and validates the payload. It accepts only the `summarize` task with a UUID v4 operation ID and 1 to 2,000 characters of text. The receiver prints the work that it accepts. Connect your own handler after those checks.

In an existing project, [install Marque](../README.md#install) and `redis@5`, then copy the example files. In this repository, Redis and the browser bundler are development dependencies. Marque itself does not depend on them at runtime.

| Variable | Used by | Value |
| --- | --- | --- |
| `MARQUE_PRIVATE_KEY` | Sender | Dedicated `0x`-prefixed 32-byte secp256k1 secret. |
| `MARQUE_AUDIENCE` | Both | The exact, case-sensitive recipient ID, set in configuration. |
| `TRUSTED_ADDRESSES` | Receiver | Approved public addresses, separated by commas. The receiver converts them to lowercase. |
| `REDIS_URL` | Receiver | The shared Redis connection. Use TLS and authentication for a remote store. |

## Keep trust in your application

Exchange public addresses through a channel that you already trust. A valid signature on an incoming request is never a reason to enroll its address. After verification, apply action permissions and validate the payload schema. A signature proves control of a key. It does not prove identity, human approval or safe instructions.

Keep private keys out of prompts, logs and browser bundles. Put signing behind a trusted tool that your agent can call. To rotate a key, enroll the public address of the new key and remove the old one. Deliver the complete envelope over a secure transport. Signatures do not encrypt payloads.

Pass the receiver's configured `aud`, not the value from the incoming envelope. Leave `now` unset outside tests. Synchronize the clocks of the receiver and of Redis. Enforce transport timeouts and rate limits before any cryptography or storage work.

## Replay storage

`consumeNonce(key, expiresAt)` records an unused key atomically until the given expiry in Unix seconds. Return exactly `true` for a new key and `false` for a key that was already used. Throw if storage fails. All receiver instances must share the store.

The recipe uses node-redis 5 and a single `SET` command with the `NX` and `EXAT` options:

```js
consumeNonce: async (key, expiresAt) => {
  const reply = await redis.withCommandOptions({ abortSignal: AbortSignal.timeout(3000) }).set(
    `marque:nonce:${key}`, '1', { condition: 'NX', expiration: { type: 'EXAT', value: expiresAt } },
  );
  if (reply !== 'OK' && reply !== null) throw new Error('unexpected nonce store response');
  return reply === 'OK';
}
```

The receiver handles one message and exits, so its client turns off the offline command queue and automatic reconnection. A failed connection or command rejects the message. A long-running service can manage reconnection itself, but it must still reject verification whenever storage is unavailable.

**Keep every consumed nonce until it expires.** Use Redis persistence and a failover policy that keep acknowledged writes, and set `maxmemory-policy noeviction`. A lost or evicted record allows a replay, and so does a fallback to a new in-memory store. A local Redis with default settings is for development only. Confirm the durability guarantees of your deployment before you rely on it.

`verify` consumes the nonce before your handler runs. To make work idempotent, store the operation status under the signing address and the signed `payload.id`. A new signature over the same request gets a new nonce, so without that check it can repeat an action. The example receiver prints the work that it accepts. It does not run your business operation, and it does not give exactly-once delivery.

## Handle failures

Narrow `VerifyResult` on `ok`. Its `reason` is a string from the exported `VerifyFailure` union. Reject the message on every failure. `sign` throws on invalid local input.

| Failure | Next step |
| --- | --- |
| `wrong audience` | Make the configured recipient IDs of both applications match exactly. |
| `expired` or `clock skew` | Check the clocks and the delivery time. Check the operation status before you retry. |
| `replay` | The envelope was already consumed. Look up the operation ID in your application. |
| `nonce store failed` | Restore storage, or fix the return type of the callback. Keep rejecting messages until then. |
| `bad version` or `malformed envelope` | Deliver a complete v2 envelope from `sign`. |
| `signer mismatch` or `verification failed` | Check for tampering, a malformed signature or JSON that Marque does not support. |
| `invalid verification context` | Pass a non-empty configured recipient ID, a nonce callback and a valid clock. |

## Check the integration

```sh
npm run check
REDIS_URL=redis://127.0.0.1:6379 npm run test:redis
```

The Redis tests send one envelope at the same time to separate receiver processes. They check that exactly one receiver succeeds, check the recorded expiry, and retry in a new process. They also check that the receiver rejects unknown addresses, tampering, wrong recipients, unsupported tasks, JSON that is too large or too deep, and unavailable storage. Each test uses its own recipient ID and lets its keys expire. The tests never flush Redis.

Also test the permissions and idempotency of your own handler, its expiry handling, and replay retention through your Redis restart and failover procedure. The included integration test restarts receivers, not your Redis deployment.
