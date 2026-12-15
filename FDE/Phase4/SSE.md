# Server-Sent Events (SSE)

> [← SOAP](../Phase5/SOAP.md) | [↑ API Architectures](../Phase3/API%20Architectures.md) | [Public APIs →](../Phase3/PublicAPIs.md)

Server-Sent Events (SSE) streams continuous, unidirectional text events from server to client over a standard long-lived HTTP connection. It is a related style to the six primary API architectures and is useful for live feeds and LLM token streaming.

## Mechanics
- A standard long-lived HTTP connection carries a stream of text events.
- The browser reconnects automatically if the connection drops.
- Traffic flows **server-to-client only**; clients send separate requests for upstream communication.

## Trade-offs
- **Pros:** Simple to implement over HTTP; automatic browser reconnection; works through most proxies and CDNs.
- **Cons:** One-way only; text-oriented; not suited to bidirectional interaction.

## When to Use
- Live feeds, notifications, progress updates, and LLM token streaming.

## FDE Application
- Choose SSE over WebSocket when the customer only needs server-to-client streaming.
- Confirm proxy/CDN buffering settings so events are delivered promptly.
- Use a separate REST endpoint for client-to-server actions.

## Related
- [API Architectures](../Phase3/API%20Architectures.md)
- [WebSocket](WebSocket.md)
- [AI Chatbots](../Phase8/AI%20Chatbots.md)

---

> [← SOAP](../Phase5/SOAP.md) | [↑ API Architectures](../Phase3/API%20Architectures.md) | [Public APIs →](../Phase3/PublicAPIs.md)
