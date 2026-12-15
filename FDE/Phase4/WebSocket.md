# WebSocket

> [← gRPC](../Phase5/gRPC.md) | [↑ API Architectures](../Phase3/API%20Architectures.md) | [Webhook →](../Phase5/Webhook.md)

WebSocket is an API architecture style that upgrades an HTTP handshake into a long-lived, stateful TCP connection. It supports persistent bidirectional full-duplex communication with JSON or binary frames over `ws`/`wss`, and is used for live chat, gaming, and collaborative apps.

## Mechanics
- An initial HTTP handshake is **upgraded** to a long-lived connection.
- Both client and server can push frames independently at any time.
- Connections are stateful, so horizontal scaling needs **sticky sessions** or shared connection routing.

## Trade-offs
- **Pros:** Sub-millisecond bidirectional messaging; no polling; low per-message overhead.
- **Cons:** Stateful connection routing, reconnection handling, and load-balancer configuration; harder to cache and inspect than plain HTTP.

## When to Use
- Live chat, multiplayer gaming, collaborative editing, live dashboards.

## FDE Application
- Use when a customer needs true two-way real-time updates, not just server-to-client feeds.
- Plan reconnection and backpressure behavior with the customer before implementation.
- For one-way feeds such as logs or LLM token streaming, prefer SSE instead.

## Related
- [API Architectures](../Phase3/API%20Architectures.md)
- [Server-Sent Events](SSE.md)
- [Webhook](../Phase5/Webhook.md)

---

> [← gRPC](../Phase5/gRPC.md) | [↑ API Architectures](../Phase3/API%20Architectures.md) | [Webhook →](../Phase5/Webhook.md)
