# Partner APIs

> [← Public APIs](PublicAPIs.md) | [↑ API Architectures](API%20Architectures.md) | [Internal APIs →](InternalAPIs.md)

Partner APIs are shared selectively with authorized B2B integrators under tighter SLA and security boundaries than public APIs.

## Characteristics
- Access granted to named partners, often via credentials or mutual TLS.
- Contractual SLAs for latency, availability, and support.
- Stronger isolation and monitoring than internal APIs.
- Usually REST or SOAP in enterprise contexts.

## Trade-offs
- **Pros:** Controlled integration surface with clear commercial obligations.
- **Cons:** Onboarding overhead, per-partner customization, and strict change coordination.

## FDE Application
- FDEs frequently build or consume partner integrations — capture the SLA and auth model in the runbook.
- Avoid partner-specific forks in the core platform; adapt at the boundary instead.
- Track each partner's version and credentials centrally.

## Related
- [API Architectures](API%20Architectures.md)
- [Public APIs](PublicAPIs.md)
- [SOAP](../Phase5/SOAP.md)

---

> [← Public APIs](PublicAPIs.md) | [↑ API Architectures](API%20Architectures.md) | [Internal APIs →](InternalAPIs.md)
