# Marque with OpenClaw

Follow the [v2 integration guide](integration.md) to add signing and verification around your agent. Keep signing in trusted application code. Verify external envelopes before they reach the agent. Your application must also check the sender's address, the allowed actions and the payload schema.

Start with the [round-trip example](../examples/round-trip.mjs). Then adapt the [Redis receiver](../examples/redis-receiver.mjs) to your inbox. Keep nonce records across process restarts, and use a signed operation ID to make work idempotent.

Give your coding agent [the v2 brief](agent.md) for the implementation details. The [v1 source](https://github.com/jackmorganxyz/marque/blob/905d5be/docs/openclaw.md) keeps the old domain-based plugin walkthrough. Its CLI and envelope format do not work with v2.
