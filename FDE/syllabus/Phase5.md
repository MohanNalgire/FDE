# Phase 5: Legacy Integration (Week 12)

> [← Phase 4](Phase4.md) | [↑ FDE Index](../../README.md) | [Phase 6 →](Phase6.md)

## 5.1 Stage 1 · Legacy & Enterprise Integration (Week 12)

> **Prerequisite:** Phase 1 · Stage 5; Phase 3 · Stage 3
> **Core technologies:** Strawberry (GraphQL), gRPC, Paramiko, XML
> **Hands-on deliverable:** Build an Anti-Corruption Layer adapter that ingests legacy XML/SFTP data into clean internal domain models.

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
	- Authentication (OAuth2, mTLS, API keys, WS-Security)
	- Secrets, certificates and SFTP keys
	- Logging, tracing and error handling
	- Retry queues and dead-letter queues
