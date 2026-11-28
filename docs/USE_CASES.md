# Use cases

Marque answers one question: which address signed this message? The receiver supplies the trust policy.

| Use case | What Marque provides | What your application supplies |
| --- | --- | --- |
| Messages between agents | Proof of the signing address and an unchanged payload. | Trusted contacts, permitted actions and delivery. |
| Webhooks or service requests | One signing key. Receivers hold only its public address. | Address enrollment, rotation, rate limits and operation idempotency. |
| Agent login | A signed response to a service's challenge. | Account linking, challenge storage, permissions and sessions. |

Start with the [integration guide](integration.md). Use the [login guide](authentication.md) only if you need sessions. An API can verify each request on its own instead.

Marque does not identify people, prevent prompt injection, encrypt messages or prove that a person approved an agent's action. Each message expires within five minutes and is bound to one recipient. Marque is not for long-term archival signatures or for messages that get forwarded to other recipients.
