# Marque with managed agents

Follow the [v2 integration guide](integration.md) to add signing and verification around your agent. A trusted tool on the host can hold the private key and sign outbound requests. Keep the key out of the model's context. Before you pass work to the agent, verify the incoming envelope and check the address trust, the permissions and the payload.

Start with the [round-trip example](../examples/round-trip.mjs). Then connect the [Redis receiver](../examples/redis-receiver.mjs) to your application. The receiving service owns the configured recipient ID, durable nonce storage and operation idempotency.

Give your coding agent [the v2 brief](agent.md) for the implementation details. The [v1 source](https://github.com/jackmorganxyz/marque/blob/905d5be/docs/managed-agents.md) keeps the old Claude Managed Agents deployment walkthrough. Its CLI and envelope format do not work with v2.
