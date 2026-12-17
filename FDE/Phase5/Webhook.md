# Webhook

> [← WebSocket](../Phase4/WebSocket.md) | [↑ API Architectures](../Phase3/API%20Architectures.md) | [SOAP →](SOAP.md)

A webhook is a reverse API: the provider sends an asynchronous HTTP POST payload to a consumer-registered callback URL when an event occurs. It uses JSON or XML over HTTP POST and is common for third-party event notifications and CI/CD triggers.

## Mechanics
- Consumer registers a callback URL with the provider.
- Provider sends an **asynchronous HTTP POST** when an event happens.
- Consumers acknowledge receipt and handle retries.

## Trade-offs
- **Pros:** Removes wasteful client polling; near-real-time notifications.
- **Cons:** Consumers must implement **signature verification, idempotency keys, and retry queues**; callback endpoints must be publicly reachable and reliable.

## When to Use
- Payment notifications, CI/CD triggers, third-party event notifications.

## FDE Application
- Treat webhook handling as production code: verify signatures, deduplicate with idempotency keys, and queue work for retries.
- Give the customer a way to replay events after an outage.
- Never assume exactly-once delivery — design for at-least-once.

## Related
- [API Architectures](../Phase3/API%20Architectures.md)
- [Pipeline](../Phase13/Pipeline.md)
- [Microservices Integration](../Phase6/MicroservicesIntegration.md)

---

> [← WebSocket](../Phase4/WebSocket.md) | [↑ API Architectures](../Phase3/API%20Architectures.md) | [SOAP →](SOAP.md)
