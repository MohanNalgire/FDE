# Phase 5: Legacy Integration (Week 12)

> [← Phase 4](Phase4.md) | [↑ FDE Index](../../README.md) | [Phase 6 →](Phase6.md)

## 5.1 Stage 1 · Legacy & Enterprise Integration (Week 12)

> **Prerequisite:** Phase 1 · Stage 5; Phase 3 · Stage 3
> **Core technologies:** Strawberry (GraphQL), gRPC, Paramiko, XML, Webhooks, OAuth2
> **Hands-on deliverable:** Build an Anti-Corruption Layer adapter that ingests legacy XML/SFTP data into clean internal domain models, and expose a secure webhook connector with idempotent retries and audit logging.

- **5.1.1** API integration styles
	- REST (resource APIs, OpenAPI contracts, pagination)
	- GraphQL (schema, queries/mutations, federation)
	- gRPC (protobuf contracts, streaming, gRPC-Web)
	- Webhooks (callback URLs, signature verification, retries)
	- SOAP/XML (WSDL, XSD, WS-Security)
	- WebSocket / Server-Sent Events (streaming)
- **5.1.2** Microservices integration patterns
	- Synchronous vs. asynchronous integration
	- API Gateway and Backend-for-Frontend (BFF)
	- Service discovery and routing
	- Saga pattern (orchestration vs. choreography)
	- Transactional Outbox and idempotency keys
	- Resilience (timeouts, retries, circuit breakers, bulkheads)
	- Contract testing and API versioning
	- Strangler Fig migration of legacy systems
- **5.1.3** Legacy and enterprise protocols
	- SFTP/FTPS file drops and batch jobs
	- ODBC/JDBC and database links
	- SOAP/XML, message queues (MQ), EDI
	- Flat files/CSV and fixed-width formats
	- Mainframe/COBOL copybooks
	- ESB and iPaaS integration
- **5.1.4** Data mapping and boundaries
	- Anti-Corruption Layer (ACL)
	- DTOs and canonical data model
	- Schema mapping and validation (XSD/JSON Schema)
	- Idempotent ingestion, deduplication and reconciliation
- **5.1.5** Security and operations
	- Authentication (OAuth2 2.0, OIDC, mTLS, API keys, WS-Security)
	- Secure credential management: vault-backed secrets, short-lived tokens, rotation, least-privilege scopes, secret scanning, no hardcoded keys
	- Secrets, certificates and SFTP keys (issuance, rotation, revocation)
	- Logging, tracing and error handling
	- Retry queues and dead-letter queues
- **5.1.6** AI connector & integration lifecycle
	- Connector design for enterprise platforms (Salesforce, ServiceNow, Jira, Slack, SharePoint, databases, file stores)
	- Versioned contracts, backward compatibility and deprecation policy
	- Health checks, SLAs, replay/DLQ, idempotent sync and change-data contracts
	- Integration lifecycle management: sandbox → pilot → production, monitoring, support ownership, runbooks
