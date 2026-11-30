# Marque with eve

Follow the [v2 integration guide](integration.md) to add signing and verification around your agent. Keep the private key in your server-side signing tool. Verify incoming envelopes before you invoke the agent. Your application owns enrollment, the address allowlist and action permissions.

Start with the [round-trip example](../examples/round-trip.mjs). Then connect the [Redis replay-store recipe](../examples/redis-receiver.mjs) to your receiver. Every receiver instance must use the same atomic, durable nonce store.

Give your coding agent [the v2 brief](agent.md) for the implementation details. The [v1 source](https://github.com/jackmorganxyz/marque/blob/905d5be/docs/eve.md) keeps the old domain-based deployment walkthrough. Its CLI and envelope format do not work with v2.
