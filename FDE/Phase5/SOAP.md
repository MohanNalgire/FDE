# SOAP

> [← Webhook](Webhook.md) | [↑ API Architectures](../Phase3/API%20Architectures.md) | [Server-Sent Events →](../Phase4/SSE.md)

SOAP (Simple Object Access Protocol) is a rigid messaging protocol using XML envelopes and WSDL contracts. It supports synchronous or asynchronous messaging with XML over HTTP, SMTP, or TCP, and remains common in legacy enterprise, banking, and regulated systems.

## Mechanics
- Strict **XML envelopes** with defined structure.
- **WSDL** contracts describe operations and data types.
- Built-in **WS-Security** and ACID transaction standards.

## Trade-offs
- **Pros:** Strict compliance, strong contracts, enterprise-grade reliability and security standards.
- **Cons:** Heavy XML parsing overhead, high verbosity, slower development compared with REST.

## When to Use
- Legacy enterprise, banking, and regulated systems that require formal contracts and WS-* standards.

## FDE Application
- Expect SOAP when integrating with older customer core systems or regulated industries.
- Keep SOAP at the edge of the platform and translate to REST/JSON for modern clients.
- Generate clients from WSDL where possible instead of hand-writing XML.

## Related
- [API Architectures](../Phase3/API%20Architectures.md)
- [API Types](../Phase3/API%20Types.md)
- [REST](../Phase3/REST.md)

---

> [← Webhook](Webhook.md) | [↑ API Architectures](../Phase3/API%20Architectures.md) | [Server-Sent Events →](../Phase4/SSE.md)
