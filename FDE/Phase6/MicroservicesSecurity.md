# Microservices Security

> [← Monitoring](MicroservicesMonitoring.md) | [↑ Microservices](Microservices.md) | [Resilience & Scaling →](MicroservicesResilience.md)

Based on *Building Microservices* by Sam Newman — chapter 9 (Security).

## Authentication and Authorization
- **Authentication** (who) vs **authorization** (what they may do).
- Common **single sign-on** implementations and the **SSO gateway**.
- **Fine-grained authorization** at the service boundary.

## Service-to-Service Security
- Allow everything inside the perimeter (fast but risky).
- HTTP(S) basic auth, **SAML / OpenID Connect**, client certificates, **HMAC over HTTP**, **API keys**.
- The **deputy problem** — a service acting on behalf of a user must carry identity forward.

## Data at Rest
- Use well-known solutions; it is all about the **keys**.
- Pick targets, decrypt on demand, encrypt backups.

## Defense in Depth
- Firewalls, logging, intrusion detection/prevention, network segregation, operating system hardening.
- **The golden rule** and baking security in; **external verification**; the human element; be frugal.

## FDE Application
- Integrate with the customer's existing identity provider rather than inventing a new one.
- Decide explicitly how identity propagates between services (deputy problem).
- Classify data at rest with the customer and encrypt backups by default.

## Related
- [Microservices](Microservices.md)
- [API](../Phase3/API.md)
- [DevSecOps](../Phase13/DevSecOps.md)

---

> [← Monitoring](MicroservicesMonitoring.md) | [↑ Microservices](Microservices.md) | [Resilience & Scaling →](MicroservicesResilience.md)
