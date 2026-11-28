# Agent login

An agent can prove that it controls an address to a service that integrates Marque. The service owns account linking, challenges and sessions. Marque does not replace OAuth or OIDC.

## Enroll the address

Link a signing address to an account through an authenticated account session or a trusted operator. Store addresses in lowercase. A signed claim that contains an email, account ID or role does not prove ownership of that account. If several agents share one private key, the service cannot tell them apart.

## Sign a challenge

The service generates a random challenge and stores it with the expected address and a short expiry, such as 60 seconds. Then it returns the challenge to the agent. Generate the challenge from cryptographically random bytes, for example with Node's `randomBytes(32)`. The address in the request is not verified yet and grants no access.

```ts
import { sign, type Hex } from '@jackmorgan/marque';

const message = await sign({ action: 'login', challenge }, {
  privateKey: process.env.MARQUE_PRIVATE_KEY as Hex,
  aud: 'my-service:login',
  ttl: 60,
});
```

Send the envelope to the service over HTTPS. Use a separate recipient ID for login and check the `action` field, so that an ordinary signed message cannot act as a login request.

## Verify and issue a session

The service does these steps in order:

1. Call `verify(message, { aud: 'my-service:login', consumeNonce })` with shared atomic replay storage. Reject any failure.
2. Check that the payload has `action: 'login'` and a challenge in the expected format.
3. Find an active account that is already linked to `result.signer.toLowerCase()`.
4. Consume the stored challenge atomically, and only if its address matches the verified signer and it has not expired. Commit this step before you create a session.
5. Issue the service's normal session with that account's permissions.

The challenge and the envelope nonce are separate. A second signature over the same challenge has a new nonce, so only consuming the challenge stops a second login. Both stores must reject requests when they fail, and both must work across all service instances.

Rate-limit both endpoints, and limit request size and depth. For browser login, bind the challenge to the session that started it, and use the service's normal CSRF protection. If session creation fails after the challenge is consumed, start a new login.

## Check and revoke

Test these cases:

- A wrong recipient ID or a wrong action.
- An unknown address.
- An expired challenge.
- A challenge that was issued to another address.
- A new signature that reuses a consumed challenge.
- Concurrent logins with one challenge. Only one consumption of a challenge may succeed.

Removing a trusted address blocks future logins. It does not end existing sessions. Store the signing address with each session, so that your application can revoke the address and its sessions together when a key is compromised. If your API verifies each request directly, you do not need this session flow.

For key setup and replay storage, see the [integration guide](integration.md). For the caller's responsibilities, see the [security policy](../SECURITY.md).
