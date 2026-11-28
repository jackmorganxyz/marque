# Marque with Flue

Follow the [v2 integration guide](integration.md) to add signing and verification around your agent. Keep signing keys in the application's secret storage. Verify incoming envelopes before you invoke the agent. Marque does not need a domain or a well-known route.

Start with the [round-trip example](../examples/round-trip.mjs). Your deployed receivers must share one atomic, durable nonce store. The [Redis recipe](../examples/redis-receiver.mjs) shows the callback contract that the store must meet. A cache that lives in one worker or one request does not meet it.

Give your coding agent [the v2 brief](agent.md) for the implementation details. The [v1 source](https://github.com/jackmorganxyz/marque/blob/905d5be/docs/flue.md) keeps the old domain-based deployment walkthrough. Its CLI and envelope format do not work with v2.
