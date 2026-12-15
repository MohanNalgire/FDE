# Public APIs

> [← Server-Sent Events](../Phase4/SSE.md) | [↑ API Architectures](API%20Architectures.md) | [Partner APIs →](PartnerAPIs.md)

Public (open) APIs are exposed to external developers. They require strict versioning, rate limiting, and OAuth/API key governance, and are most often built with REST or GraphQL.

## Characteristics
- Documented for an unknown audience of external developers.
- Stable, versioned contracts — breaking changes are costly.
- Rate limits, quotas, and API keys or OAuth for access control.
- Developer portal, sandbox, and clear error responses.

## Trade-offs
- **Pros:** Ecosystem reach, partner integration, platform adoption.
- **Cons:** Security exposure, support burden, long-lived backward-compatibility commitments.

## FDE Application
- Confirm the customer's public API governance (versioning policy, auth model, rate limits) before integrating.
- Treat public contracts as immutable from the FDE side — adapt locally rather than relying on upstream changes.
- Include API key rotation and rate-limit handling in integration runbooks.

## Related
- [API Architectures](API%20Architectures.md)
- [Partner APIs](PartnerAPIs.md)
- [REST](REST.md)

---

> [← Server-Sent Events](../Phase4/SSE.md) | [↑ API Architectures](API%20Architectures.md) | [Partner APIs →](PartnerAPIs.md)
